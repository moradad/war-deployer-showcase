# WAR 部署工具

把原来手工执行的「停服 → 备份 → 清缓存 → 放新包 → 启动 → 验证」固化成一次点击。
Windows 与银河麒麟 V10 共用同一个 jar，同时提供图形界面和命令行两种用法。

![主界面](screenshots/01-deploy-overview.png)

> 本仓库是工具的功能展示页，界面截图已做脱敏处理，源码暂未公开。

## 功能概览

- **一键部署**：默认 8 步流程，启用配置预设时自动扩展为 10 步，右侧逐步点亮并实时输出日志。
- **失败自动回滚**：备份完成后的任意步骤失败，会自动停服、清理、恢复旧包、重启并复检。
- **版本可追溯**：记录 war 的文件时间、大小和 SHA-256 前 8 位，同版本不同构建也能区分。
- **备份管理**：按保留份数自动清理，支持一键回滚到任意历史版本。
- **配置中心**：集中修改已部署应用里的 MySQL、Redis、Elasticsearch、InfluxDB 连接参数，行级替换、保留注释与键顺序。
- **端口管理**：可直接修改 Tomcat `server.xml` 的 HTTP Connector 端口，写入前自动备份。
- **服务健康探测**：MySQL 读握手包、Redis 发 `PING`、ES 查集群健康、InfluxDB 查 `/ping`、应用走 HTTP。
- **日志查看**：支持尾部行数、级别过滤、暂停刷新与编码自动识别。
- **跨平台**：Windows 使用服务或 `bin` 脚本启停，Linux/麒麟使用 `systemd` 或 `bin` 脚本。

## 部署流程

| 步骤 | 内容 |
| --- | --- |
| 1 部署前检查 | 目录结构、war 完整性、磁盘空间、备份目录合法性、权限与服务探测 |
| 2 停止 Tomcat | 服务方式或脚本方式停止，等待端口释放 |
| 3 备份旧版本 | 旧 war 复制到备份目录，可选压缩已解压目录 |
| 4 清理旧部署 | 清理 `webapps` 下的应用目录、war、`work` 与 `temp` 缓存 |
| 5 初始化目录 | 按配置补建日志、工作目录 |
| 6 放入新包 | 先写 `.part` 再改名，避免留下半包；同时归档到 `releases/` |
| 7 启动 Tomcat | 服务方式或脚本方式启动，自动注入必要环境变量 |
| 8 健康检查 | 轮询应用地址，连续命中成功状态码才判定完成 |
| 9 预解压 war（条件） | 选择预设且允许预解压时执行，避免 Tomcat 再次展开覆盖配置 |
| 10 套用配置（条件） | 将选定预设写入解压后的配置文件 |

## 界面预览

### 主部署界面

左侧选源包与 Tomcat，右侧是部署步骤和实时日志，底部是备份版本与日志页签。

![主界面](screenshots/01-deploy-overview.png)

### 配置中心

按 MySQL 主库 / 共享库 / 故障诊断库、Redis、Elasticsearch、InfluxDB 分组维护连接参数，并内置服务健康表。

![配置中心](screenshots/02-config-center.png)

### 高级设置

可配置 Tomcat 目录、应用名、探测端口、超时、备份策略、日志编码与界面缩放等。

![高级设置](screenshots/03-advanced-settings.png)

### 选择 Tomcat 根目录

目录选择器会校验 `bin`、`conf`、`webapps` 结构，避免选错目录。

![选择 Tomcat 根目录](screenshots/04-tomcat-folder.png)

## 构建与启动

```text
war-deployer/
├── build.bat / build.sh     # 编译打包
├── run.bat / run.sh         # 启动器：无参数开界面，带参数走命令行
├── config.properties        # 配置（首次运行自动生成）
└── deployer.jar             # 构建产物
```

- Windows：运行 `build.bat` 构建，`run.bat` 启动。
- Linux / 麒麟：`sh build.sh` 构建，`./run.sh` 启动。

运行环境：JDK / JRE 8；Tomcat 8.x / 9.x；停启 Windows 服务或 systemd 单元需要管理员 / root 权限。

## 命令行用法

```sh
java -jar deployer.jar deploy --war=/opt/release/WebApp.war
java -jar deployer.jar check  --war=/opt/release/WebApp.war
java -jar deployer.jar backup
java -jar deployer.jar rollback
java -jar deployer.jar rollback --dir=/opt/backup/WebApp/20261130_144202
java -jar deployer.jar list
java -jar deployer.jar config show
java -jar deployer.jar config apply --profile=prod
java -jar deployer.jar tomcat port show
java -jar deployer.jar tomcat port set --port=8081
```

选项可覆盖配置文件：`--tomcat` `--app` `--port` `--host` `--backup` `--keep`
`--service` `--stop-timeout` `--health-timeout` `--profile` `--port-auto` `--fail-fast`。

退出码：`0` 成功、`1` 执行失败、`2` 参数或环境错误，便于接入流水线。

## 安全边界

- 所有删除、写入、备份与还原都限制在配置指定的 Tomcat 目录与备份目录内。
- 删除前校验目标必须位于 Tomcat 根目录内，且不等于根目录或 `webapps` 本身。
- 备份目录不允许位于 `webapps` 内部，避免被下一次清理误删。
- 回滚、删除备份均需二次确认。
- 配置预设存放在本地 `profiles/` 目录，不随仓库分发，避免提交生产密码。

## 说明

- 本仓库仅用于展示工具形态与功能，不包含可运行源码。
- 截图中的地址、库名、路径与账号信息均为脱敏后的示例值。
