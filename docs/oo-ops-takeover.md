# OpenObserve 运维接管分析(ohmymcp → herdr-ccoe)

2026-12-04,基于 lan-linux 实勘。查询面已由 openobserve-mcp 承担(对照
clickhouse-mcp 定位),本文只分析 ccoe 要接的部署/健康/数据面。

## 现状实勘

| 维度 | 事实 |
|---|---|
| 部署形态 | docker compose(ohmymcp 项目),单容器,5080 端口 |
| 镜像 | `public.ecr.aws/zinclabs/openobserve:latest`(**未 pin**,舰队标准偏差;无 watchtower label,升级目前无人管) |
| 容器 | distroless(无 sh/curl/id),**容器内 healthcheck 不可行**,现有 compose 也无 healthcheck |
| Env | 仅 `ZO_ROOT_USER_EMAIL/PASSWORD`;无 ZO_DATA_DIR/retention/内存上限配置(全默认) |
| 数据 | `~/srv/openobserve/data`(违反 /opt 标准,已登记低紧迫债务)96M;容器内 root 写,属主 root:root |
| 主机 | 磁盘 1.4T 用 8%;内存 62G 用 5G——水位当前无压力 |
| 凭据 | root(查询/管理,`~/srv/openobserve/.env`)+ **单一共享 ingest Basic token**(`~/srv/openobserve/clients/otlp.env`,OTEL_EXPORTER_OTLP_HEADERS) |
| 流 | 21 条:traces 1(单一 `default` 流)、metrics 18(per-metric:gh-mcp 的 mcp_*、vuln-db 的 vuln_db_*、http_client_duration_*)、metadata 1、**logs 0** |
| 在发遥测 | 确认:gh-mcp、vuln-db-server;待确认:pve-mcp(流中无其名)、harness-call tlm 面 |

## 1) ccoe 运维面覆盖(对照 ch 四面)

| ch 模式 | oo 对应物 | 现状/动作 |
|---|---|---|
| deploy(sudo tee 真源 + compose -p) | ohmymcp compose 即真源(git pull + up -d) | 已有;**补 pin 版本** |
| health | `/healthz` 外部探活 | compose healthcheck 加不了(distroless),ccoe 面自己 curl 探 + 磁盘/内存水位 |
| query(@clickhouse/client HTTP 道) | 已归 openobserve-mcp | 不重建;ccoe 巡检直接用其 StreamList/SearchSQL |
| app:每应用一库 + INSERT-only + 配额 | 单 org + 共享 ingest token + OTEL_SERVICE_NAME 区分 | 当前 3 消费端规模下**不建** per-service 账号;配额对照物是 per-stream retention |
| 密码入金库 | root + ingest token 入金库 | 真源落点不变(host 文件 600);金库做轮换源头 |

## 2) 架构差异对接管的影响

- **内嵌存储 vs 外部 CH**:单二进制内嵌(WAL + parquet + 内存缓存),无外部依赖。升级从"多容器编排"简化为"换镜像重启",**但升级即数据迁移**:local 模式跨版本不保证兼容,迁移自动跑且不可逆。升级流程必须前置数据目录快照。
- **隔离模型不同**:CH 的库/账号/配额体系在 oo 里是 org/stream/retention。舰队是单 org(default)+ 服务名区分,隔离弱一级但够用;不要照搬"每应用一账号"。
- **懒删除**:retention/删流都靠后台 compactor 压实,磁盘回收滞后于删除——水位告警要留滞后余量。
- **distroless**:一切诊断只能 docker logs + HTTP API,exec 不存在。

## 3) 消费面归一(零客户端改动)

三条消费道(gh-mcp 遥测、harness-call tlm、openobserve-mcp 查询)+ ingest 客户端(pve-mcp、vuln-db-server,全是 env 驱动的无状态 OTLP/SDK 客户端)。**endpoint/凭据真源只有两处**:`~/srv/openobserve/clients/otlp.env`(ingest)+ 各服务 `~/srv/<svc>/.env`(模板在 ohmymcp `services/*/env.template`)。ccoe 接管真源与轮换,客户端不用动;唯一跨仓同步点是 ohmymcp 的 env template(port/endpoint 变更时 git pull 一次)。

## 4) 坑(按优先级)

1. **retention 未设**(默认≈永久):metrics 18 条只增不删,是唯一无声增长维度。96M/1.4T 无压力,但接管后应显式定 per-stream retention(如 metrics/traces 30d)。
2. **latest 未 pin + 升级路径空白**:它没被 watchtower 盯(对),也没人管升级(空)。pin minor + 成文升级流程:快照→改 tag→up -d→healthz→StreamList 对照(21 流基线在上表)。
3. **logs 信号缺失**:gh-mcp 号称三信号、Rust 侧有 appender-tracing 桥,但 OO 无任何 logs 流——导出配置未生效或走了别处。首巡任务。(已处置 2026-12-04,见下文坑3处置注记)
4. **traces 单一 default 流**:跨服务合并存储,查询靠 service name 过滤;是否按服务分流取决于 resource 里 service.name 是否传到(版本行为待查)。首巡任务。
5. **数据目录债务**:`~/srv` → `/opt` 迁移须停容器(root 写入);属主保持 root,不要套 1000:0/2775 模板。低紧迫。
6. **S3/local**:保持 local。S3 模式引入外部依赖,单机舰队不值得;代价是备份=停容器 rsync(或快照)。
7. **共享 ingest token**:单点吊销=全舰队换 env;当前规模可接受,轮换流程写进运维文档即可。

## 建议首批动作

**裁定(2026-12-04)**:拆栈进 herdr-ccoe(照 ClickHouse 模式);下方 1/3/4 折进拆
栈首窗一次落。cutover 五步序(数据 bind 挂载全程不动,容器名/端口/卷全保):

1. ccoe 栈渲染就绪(pinned tag + retention)
2. host:`docker compose -p ohmymcp down openobserve`(旧栈停删;必须先于③,
   否则 container_name openobserve + 5080 撞名)
3. ccoe `compose -p <ccoe> up -d` 接管名字与端口
4. 验收:/healthz + StreamList 对照 21 流基线 + ingest token 不变(客户端零改动)
5. ohmymcp 拆栈提交(compose 删块 + README/CLAUDE.md/data-mount 表 +
   docs/openobserve.md 所有权注记),host git pull 后 up -d 确认孤儿不再被拉起

分工:①③④ ccoe;②⑤ 本仓。触发点 = ccoe 侧发『cutover 就绪』。

**Retention 实测(2026-12-04,t79)**:
`PUT /api/{org}/streams/{name}/settings?type=metrics`
body `{"data_retention":30}` → 200,readback 生效;试点 mcp_requests 已设 30d。
比全局 env 更细:per-stream 优先,指标类先铺,logs 流出现后再定。

1. pin 镜像 tag(查 latest 当前版本号 → `:<ver>`,走 ohmymcp 仓 PR)
2. ccoe 探活 + 水位(data 目录 / 磁盘 / 内存三阈值)
3. 定 retention 并验证 compactor 生效
4. 首巡疑点:logs 缺失、traces 单流、pve-mcp 是否在发
5. 升级流程成文(含快照步骤)
6. /opt 迁移(可选,停机窗口做)

**坑3 处置注记(2026-12-04,t79 首巡,裁定:维持现状)**:

- 链路完好:`openobserve_init()` 默认三信号全开,logs exporter 走
  `/api/default/v1/logs` + `stream-name: default` 头(与 traces/metrics 同址
  同 token);容器内实勘 root handler 已挂 `LoggingHandler(WARNING)`。
- 缺失根因 = 零记录可导出,非配置缺:handler 门槛 WARNING(gh-mcp 有意的
  量控设计)+ root logger 默认 WARNING,而服务日志几乎全 INFO(含 mcp 框架
  的工具失败行,`logger.info`)。OO 懒建流 → 无 logs 流。
- 端到端实证:docker exec 复现 init 链发 WARNING probe → logs `default`
  流即时出现,读回 `severity=WARN, service_name=gh-mcp`。流基线 21→22,
  probe 流留基线里,retention 铺设带 logs。
- 裁定:不降门槛(维护量控初衷),真出 WARNING 自然建流。
- 更正:gh-mcp 无 Rust 组件,"appender-tracing 桥"系记忆串台(那是
  openobserve Rust SDK 概念);实际桥是 Python opentelemetry
  `LoggingHandler`。
