# 实践拓展 · Docker 容器技术综合实验

[← 返回仓库总览](../README.md)

本目录归档第七组在《操作系统原理》实践拓展模块中完成的**《Docker 容器技术综合实验》**全部成果（涵盖实验一至实验八以及两项工程拓展），围绕**“镜像 → 容器 → 仓库 → 服务 → 编排”**五层主线，完整实践从单机离线镜像加载到 11 种常用软件容器化、私有镜像仓库 TLS 治理、Docker Compose 编排与 Redis 三主三从集群部署的全链路操作。

---

## 基本信息与小组成员分工

- **完成时间**：2026 年 12 月
- **实验环境**：
  - **实验一至实验六**：`cg` 实验主机（Ubuntu `14.04.5 LTS` 容器化环境、内核 `4.4.0-131-generic`、Docker `19.03.5`、docker-compose `1.8.0`、存储驱动 `overlay2`、`jpetazzo/dind` + `registry_net 172.20.0.0/16`、Harbor `v1.2.2`）
  - **实验七至实验八**：希冀平台 DIND 环境（Ubuntu `18.04.3 LTS` 内核环境）
- **小组分工**（据综合实验报告第 12.2 节）：

| 成员 | 实验分工（实验一至实验六） | 报告与整合 |
| :---: | :--- | :--- |
| 袁浩哲 | 实验一（镜像加载与运行）、实验二（容器生命周期与端口映射） | 提供实验素材 |
| 徐钰东 | 实验三（`commit` / `Dockerfile` 镜像制作）、实验六（自定义 Nginx 镜像） | 报告撰写、统稿、流程图与章节结构 |
| 高翔 | 实验四（容器互联）、实验五（Docker Hub 与本地 `registry:2`） | 报告撰写、统稿、流程图与章节结构 |
| 常一豪 | 实验五（Harbor 1.2.2 部署与跨主机 HTTPS 证书配置） | 报告撰写、统稿 |

> 注：实验七、实验八由对应单次实验报告与截图整合而成，原始单次报告未标注个人分工，此处保持与综合实验报告一致，不作额外推测。

---

## 文件清单

| 序号 | 文件 | 类型 | 说明 |
| :---: | :--- | :---: | :--- |
| 1 | [Docker容器技术综合实验报告.docx](./Docker容器技术综合实验报告.docx) | DOCX（111 页） | 12 章完整技术报告，含原理说明、命令清单、运行截图、拓展方案与排错总结 |
| 2 | [Docker容器技术综合实验汇报.pptx](./Docker容器技术综合实验汇报.pptx) | PPT（21 页） | 综合实验汇报演示文稿，涵盖 8 组实验、拓展实践与复盘反思 |
| 3 | [Docker容器技术综合实验汇报演讲稿.docx](./Docker容器技术综合实验汇报演讲稿.docx) | DOCX（7 页） | 与 21 页汇报 PPT 对应的完整口头汇报讲稿 |
| 4 | [实践拓展.mp4](./实践拓展.mp4) | MP4 视频（18:55，约 103.5 MB） | Docker 容器技术综合实验完整汇报录制视频（Git LFS） |
| 5 | [实践拓展部分演示视频.mp4](./实践拓展部分演示视频.mp4) | MP4 视频（02:57，约 7.2 MB） | Docker 实践拓展操作演示录屏视频（Git LFS） |

---

## 实验主线与架构概览

```mermaid
flowchart LR
    E1["实验一~二<br/>镜像导入与容器生命周期"] --> E3["实验三 / 六<br/>commit 与 Dockerfile 构建"]
    E3 --> E4["实验四<br/>--link 与 /dev/tcp 互联"]
    E4 --> E5["实验五<br/>Hub / registry:2 / Harbor TLS"]
    E5 --> E7["实验七<br/>11 种常用软件容器化"]
    E7 --> E8["实验八<br/>Compose 编排与 Redis 集群"]
    E8 --> EXT["拓展实践<br/>多阶段瘦身与安全加固"]
```

---

## 八组核心实验内容总览

### 实验一：离线镜像加载与容器初体验
- 通过 `docker load` 导入离线归档包，针对归档缺失元数据导致的 `<none>:<none>` 现象，使用 `docker tag` 补齐仓库名与标签。
- 对比运行 `hello-world` 与 `ubuntu:16.04`，掌握前台交互（`-it`）、后台守护（`-d`）及 `docker logs` 日志查看。

### 实验二：容器生命周期与 Web 端口发布
- 基于 `ubuntu:20.04` 完整验证容器状态迁移：`created → running ↔ paused → exited → removed`。
- 对比 `docker exec` 与 `docker attach` 的退出影响，验证 `docker export` / `import` 快照导出丢失层历史与启动命令的特性。
- 使用 `training/webapp` 验证 `-P`（随机映射如 `32768`）与 `-p 5000:5000`（指定端口映射）的对外服务发布。

### 实验三：两条镜像制作路线对比
- 验证 `httpd:2.4.52` 运行后，分别以两种方式制作包含 `gcc` 与自定义用户的镜像：
  - **交互提交（`docker commit`）**：构建 `cg/my_ubuntu:v2.0`，直观快速但不可追溯、包含冗余缓存。
  - **声明式构建（`Dockerfile`）**：构建 `cg/ubuntu_gcc:v1.0` 与 `:dev`，创建非特权用户 `cg`（`uid=1000`）并完成 C 程序编译与运行验证，体现可复现、可审计、可利用层缓存的工程优势。

### 实验四：容器互联与极简网络验证
- 使用 `--link web:pyweb` 建立容器别名连接，检查容器内 `/etc/hosts` 条目与 `PYWEB_*` 环境变量注入。
- 针对极简容器缺少 `curl` / `wget` 且无外网源的受限环境，直接使用 Bash 内置 `/dev/tcp` 手工发送 HTTP 请求完成连通性验收。

### 实验五：镜像仓库与跨主机 TLS 全链路
- 完整贯通三级仓库场景：
  1. **公共仓库**：Docker Hub 推送拉取 `casesense/hello-world`。
  2. **本地私有仓库**：部署 `registry:2`，通过 `/v2/_catalog` 与本地目录落盘验收。
  3. **企业级仓库与跨主机通信**：利用 `jpetazzo/dind` 模拟跨主机（`172.20.1.1/.2`、`172.20.2.1/.2`），分别配置 `insecure-registries`（HTTP）与自签名 CA 证书（含 `SAN=IP`，分发 `ca.crt` 至 `/etc/docker/certs.d/`）完成 **Harbor 1.2.2** 跨主机 HTTPS 推拉。
- 提炼**“协议 → 信任 → 可达”三层诊断链**：
  - `server gave HTTP response to HTTPS client` → 协议与 `insecure-registries` 配置层；
  - `x509: certificate signed by unknown authority / IP SANs` → 证书信任与 SAN 校验层；
  - `no route to host` → 访问地址、服务映射与端口可达层。

### 实验六：自定义 Nginx 服务镜像
- 编写精简 3 行 `Dockerfile`，以官方 `nginx` 为基础替换默认首页为 `my first nginx image`，构建 `mynginx:v1.0` 并通过端口映射访问验收。

### 实验七：11 种常用软件容器化部署
遵循**“取（拉取/加载）→ 看（镜像/配置）→ 跑（参数/挂载/映射）→ 验（功能访问）”**四步法，全部验证通过：

| 类别 | 容器化软件与版本 | 关键关注点 |
| :--- | :--- | :--- |
| 基础系统 | Ubuntu、CentOS 7 | DIND 兼容性（选用 `ubuntu:20.04`，避免 ≥22 版本兼容问题） |
| Web 与应用服务器 | Nginx、Apache (`httpd:2.4.52`)、Tomcat | 端口映射、冲突排查、静态/动态页面挂载 |
| 语言运行时 | Node.js `16.5.0`、Python `3.6.5`、PHP `5.6-fpm` | `php-fpm` 不提供 HTTP，需与 Nginx 通过 `fastcgi_pass php:9000` 联动 |
| 数据库与缓存 | MySQL `8.0.19`、Redis、MongoDB `4.2.3` | 认证参数（如 MongoDB `--auth`）、数据持久化与客户端连接验收 |

### 实验八：Docker Compose 编排与 Redis 三主三从集群
- **单机多服务编排（Flask + Redis）**：
  - 编写 `docker-compose.yml` 管理构建、默认网络与服务依赖；`FLASK_RUN_HOST=0.0.0.0` 允许容器外访问；在 `app.py` 中实现 5 次连接重试以应对 `depends_on` 仅管启动顺序不管服务就绪的时间窗。
  - 对比 `up` vs `up -d`（前后台）以及 `down` vs `down -v`（是否删除数据卷，验证重启后计数归 1）。
- **Redis 5.0 三主三从集群部署**：
  - 规划静态子网 `172.50.0.0/16` 与 `172.30.0.0/16`，编排 6 个节点、共映射 **12 个端口**（数据端口 `6391–6396` + 集群总线端口 `16391–16396`）。
  - 执行 `redis-cli --cluster create` 完成槽位初始化，通过 `cluster check` 确认 `All 16384 slots covered`（3 个 master 分别负责 `0-5460`、`5461-10922`、`10923-16383`，3 个 slave 通过 `replicates` 绑定主节点），并使用 `redis-cli -c` 验证跨槽 `MOVED` 自动重定向读写。
  - 记录并分析单机模拟多节点产生的 `WARNING: Some slaves are in the same host as their master` 容灾局限。

---

## 实践拓展与工程进阶

在汇报实践与报告第 11 章中，围绕真实生产落地展开多项延伸实践与方案设计：

1. **镜像瘦身（多阶段构建实践）**：
   - 使用 `Dockerfile.multistage` 分离编译环境与运行环境，将实验三镜像 `cg/ubuntu_gcc:v1.0`（**272 MB**）成功瘦身至 `cg/ubuntu_multi:v1.0`（**134 MB**，体积缩减约 **51%**）；报告亦给出基于 `scratch` 静态编译至数 MB 及 `.dockerignore` 上下文控制方案。
2. **容器安全加固实践**：
   - 通过 `Dockerfile.secure` 与 `run_secure.sh` 实现密码运行时注入（`-e ROOT_PASS` 替代明文固化）、`USER cg` 非 root 运行以及 `--cap-drop ALL` 内核能力裁剪，并经 `docker history`、Shell 提示符与 `sysctl` 权限拒绝结果完成验证。
3. **生产治理延伸方向**（报告第 11.3–11.5 节）：
   - Compose `healthcheck` + `condition: service_healthy` 与 Secrets 管理；
   - `registry:2` 垃圾回收（`garbage-collect`）与新版 Harbor 的 RBAC、保留策略、Trivy 漏洞扫描；
   - Kubernetes 对接私有 Harbor 仓库（`imagePullSecrets` 与节点级 CA 证书分发）。

---

## 关键排错经验总结

项目复盘沉淀出 **5 条核心工程判断** 与 **16 项高频问题排错手册**（完整对照表见报告表 12-1）：

1. **存在 ≠ 运行**：`docker load` 缺失标签出现 `<none>`、`export/import` 丢失启动命令，需先修复元数据再运行。
2. **运行 ≠ 可用**：容器进程 `Up` 不代表服务可访问（如 Flask 默认绑定 `127.0.0.1`、`php-fpm` 需联动 Nginx）。
3. **启动 ≠ 就绪**：`depends_on` 只管启动顺序，应用侧需实现重试或结合健康检查等待依赖就绪。
4. **映射 ≠ 互通**：Redis 集群必须同时映射数据端口与 `+10000` 总线端口，初始化须使用节点可达真实 IP，读写需加 `-c` 跟随重定向。
5. **明文 ≠ 安全**：避免将密码与构建工具链留在最终镜像层，结合非 root 与最小内核能力原则降低共享内核风险面。
