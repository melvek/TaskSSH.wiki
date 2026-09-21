# TaskSSH Wiki - inventory.yaml 功能与使用说明

## 一、概述

`inventory.yaml` 是 TaskSSH 的清单文件，用于定义：

- 服务器组与主机
- 认证信息
- 业务参数（变量）
- 任务（由 Action 组成）

默认文件名为 `inventory.yaml`，可通过 `-i` 参数指定其他路径。

```
taskssh <task> <server group / hosts...> -i /path/to/inventory.yaml
```

## 二、文件结构总览

```yaml
# 全局变量
global_vars:
  port: 22
  username: deploy
  password: "密文"

# 服务器组
servers:
  group_name:
    vars:
      service_path: /opt/app/
    hosts:
      host_1: 1.2.3.4
      host_2:
        host: 1.2.3.5
        port: 2222

# 任务
tasks:
  task_name:
    steps:
      - name: "步骤名"
        action: action_name
        with:
          key: "value"
```

三个顶层字段：

| 字段 | 必填 | 说明 |
|---|---|---|
| `global_vars` | 否 | 全局默认参数 |
| `servers` | 是 | 服务器组与主机 |
| `tasks` | 否 | 自定义任务 |

## 三、global_vars

全局默认参数，会被服务器组和主机继承。

```yaml
global_vars:
  port: 22
  username: deploy
  password: "2dO7ObeRBjqyuKkMpV6Xkg=="
  service_path: /opt/app/
  app_name: my-app
```

### 3.1 保留字段

| 字段 | 说明 |
|---|---|
| `port` | SSH 端口 |
| `username` | 登录用户名 |
| `password` | 加密后的密码 |
| `identity_file` | 私钥文件路径 |
| `passphrase` | 私钥口令（加密） |

### 3.2 自定义字段

除保留字段外，其他字段会进入 `extraFields`，可用于变量替换。

```yaml
global_vars:
  service_path: /opt/app/
  command: "systemctl restart my-app"
  package_path: "./dist/app.jar"
```

## 四、servers

定义服务器组与主机。

### 4.1 基本结构

```yaml
servers:
  group_name:
    vars:
      # 组级变量
    hosts:
      # 主机列表
```

### 4.2 主机写法

#### 简写形式

```yaml
hosts:
  web_1: 192.168.1.1
```

使用全局参数，主机名 `web_1`，IP `192.168.1.1`。

#### 完整形式

```yaml
hosts:
  web_2:
    host: 192.168.1.2
    port: 2222
    username: root
    password: "密文"
    remote_path: /data/app/
```

除 `host` / `port` / `username` / `password` 外的字段进入 `extraFields`。

### 4.3 组级变量

```yaml
servers:
  prod:
    vars:
      service_path: /opt/prod/
      command: "sh /opt/prod/restart.sh"
    hosts:
      web_1: 192.168.1.1
      web_2: 192.168.1.2
```

`vars` 会合并到组内所有主机。

### 4.4 变量继承

```
global_vars  →  servers.<group>.vars  →  hosts.<host>.extraFields
```

低优先级被高优先级覆盖。

```yaml
global_vars:
  service_path: /opt/default/

servers:
  prod:
    vars:
      service_path: /opt/prod/     # 覆盖 global
    hosts:
      web_1:
        host: 192.168.1.1
        service_path: /opt/web1/   # 覆盖组级
```

### 4.5 跨组同名主机

不同组可以有同名主机：

```yaml
servers:
  prod:
    hosts:
      web_1: 10.0.1.1
  uat:
    hosts:
      web_1: 10.0.2.1
```

主机标识为 `组名/主机名`，互不冲突：

```
prod/web_1  -> 10.0.1.1
uat/web_1   -> 10.0.2.1
```

## 五、tasks

定义自定义任务。

### 5.1 基本结构

```yaml
tasks:
  task_name:
    steps:
      - name: "步骤名"
        action: action_name
        with:
          key: "value"
```

### 5.2 字段说明

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 否 | 步骤名，仅用于日志 |
| `action` | 是 | 动作类型 |
| `with` | 否 | 动作参数 |
| `delay` | 否 | 执行后等待秒数，默认 `0` |

### 5.3 可用 Action

通过 `taskssh -h` 查看所有可用 Action。

| Action | 说明 |
|---|---|
| `command` | 执行远程命令 |
| `push` | 上传文件到远程 |
| `fetch` | 从远程下载文件 |

### 5.4 覆盖内置任务

用户定义的同名任务会覆盖内置任务：

```yaml
tasks:
  command:
    steps:
      - name: "打印环境"
        action: command
        with:
          command: "echo $USER@$HOSTNAME"
      - name: "执行用户命令"
        action: command
        with:
          command: "${command}"
```

此后 `taskssh command ...` 执行用户定义的任务。

### 5.5 示例：标准发布流程

```yaml
tasks:
  release:
    steps:
      - name: "上传新版本"
        action: push
        with:
          file: "./dist/${app_name}-${version}.jar"
          dest: "${service_path}"
          force: true

      - name: "备份旧版本"
        action: command
        with:
          command: "cp ${service_path}app.jar ${service_path}app.jar.bak"

      - name: "替换文件"
        action: command
        with:
          command: "mv ${service_path}${app_name}-${version}.jar ${service_path}app.jar"

      - name: "重启服务"
        action: command
        with:
          command: "systemctl restart ${app_name}"
        delay: 5

      - name: "健康检查"
        action: command
        with:
          command: "curl -sf http://localhost:8080/health"
```

## 六、变量替换

### 6.1 语法

`${key}` 会被替换为变量池中的值。

```yaml
with:
  file: "./dist/${app_name}-${version}.jar"
  dest: "${service_path}"
```

### 6.2 变量来源与优先级

按优先级从低到高：

| 层级 | 来源 | 说明 |
|---|---|---|
| 1 | `global_vars` | 全局默认 |
| 2 | `servers.<group>.vars` | 服务组 |
| 3 | `hosts.<host>.extraFields` | 单台服务器 |
| 4 | CLI 参数 | 命令行指定，优先级最高 |

### 6.3 递归替换

`${key}` 支持递归展开，最多 4 层。

```yaml
global_vars:
  app_name: my-app
  dir: /opt/${app_name}
  service_path: ${dir}/current
```

`${service_path}` 会展开为 `/opt/my-app/current`。

### 6.4 严格模式

未解析的 `${var}` 会直接报错，不会静默保留。

```
ERROR: Unresolved variable(s): [version] in "./dist/${app_name}-${version}.jar"
```

### 6.5 shell 变量

命令中如需 shell 变量，用不带花括号的写法：

```yaml
with:
  command: "echo $HOME && ls -la ${service_path}"
```

- `$HOME` 原样传给 shell
- `${service_path}` 由 TaskSSH 替换

### 6.6 内置变量

| 变量 | 说明 |
|---|---|
| `date` | 当前日期，格式 `yyyyMMdd` |

```yaml
with:
  command: "cp app.jar app.${date}.jar"
```

## 七、CLI 参数注入

命令行指定的参数会注入变量池，覆盖清单中的同名变量。

```bash
taskssh push prod -f app.jar -d /opt/app/
```

| CLI 参数 | 注入变量 |
|---|---|
| `-e` / `--execute` | `command` |
| `-f` / `--file` | `file` |
| `-d` / `--dest` | `dest` |
| `-F` / `--force` | `force` |
| `-B` / `--backup` | `backup` |

内置任务的 `with` 里写 `${file}` / `${dest}` 等占位符，CLI 传值后会被替换。

## 八、认证配置

支持三种认证方式，按优先级尝试。

### 8.1 密码认证

```yaml
hosts:
  web_1:
    host: 192.168.1.1
    username: deploy
    password: "2dO7ObeRBjqyuKkMpV6Xkg=="
```

密码用 `taskssh encrypt "明文"` 生成。

### 8.2 公钥认证

```yaml
hosts:
  web_1:
    host: 192.168.1.1
    username: deploy
    identity_file: ~/.ssh/id_rsa
```

`~` 自动展开为 home 目录。

### 8.3 私钥 + 口令

```yaml
hosts:
  web_1:
    host: 192.168.1.1
    username: deploy
    identity_file: ~/.ssh/id_rsa
    passphrase: "密文"
```

### 8.4 混合认证

```yaml
hosts:
  web_1:
    host: 192.168.1.1
    username: deploy
    identity_file: ~/.ssh/id_rsa   # 优先公钥
    password: "密文"               # 失败时回退密码
```

### 8.5 终端交互输入

未配置密码或口令时，从终端读取：

```
deploy@192.168.1.1's password: 
```

多台主机共享缓存，只弹一次。

## 九、完整示例

```yaml
global_vars:
  port: 22
  username: deploy
  password: "2dO7ObeRBjqyuKkMpV6Xkg=="
  app_name: my-app
  version: "1.0.0"
  service_path: /opt/app/

servers:
  prod:
    vars:
      service_path: /opt/prod/
    hosts:
      prod_1: 192.168.1.1
      prod_2:
        host: 192.168.1.2
        port: 2222
        identity_file: ~/.ssh/id_rsa

  uat:
    vars:
      service_path: /opt/uat/
    hosts:
      uat_1: 192.168.2.1

tasks:
  release:
    steps:
      - name: "上传应用包"
        action: push
        with:
          file: "./dist/${app_name}-${version}.jar"
          dest: "${service_path}"
          force: true
          backup: true

      - name: "重启服务"
        action: command
        with:
          command: "systemctl restart ${app_name}"
        delay: 5

      - name: "健康检查"
        action: command
        with:
          command: "curl -sf http://localhost:8080/health"

  collect-logs:
    steps:
      - name: "下载日志"
        action: fetch
        with:
          file: "/var/log/${app_name}.log"
          dest: "./logs/"
          force: true
```

使用：

```bash
# 发布到生产
taskssh release prod -i inventory.yaml -y

# 收集 UAT 日志
taskssh collect-logs uat -i inventory.yaml -y
```

## 十、常见问题

### 10.1 主机名重复会怎样

- 同组内重复：后覆盖前
- 跨组重复：支持，标识为 `组名/主机名`

### 10.2 变量未定义会怎样

报错，提示缺失的变量名和所在字段。

### 10.3 密码明文可以吗

可以，但不推荐。用 `taskssh encrypt` 加密。

### 10.4 任务的 `with` 里写什么

只写 action 支持的参数，以及这一步特有的值。共享参数放 `global_vars` / group / host。

### 10.5 如何调试

用 `-l` 只列出目标主机，不执行：

```bash
taskssh release prod -l
```

### 10.6 如何覆盖清单中的值

用 CLI 参数：

```bash
taskssh release prod -e "custom command" -f custom.jar
```

CLI 优先级最高，覆盖清单中的同名变量。

---

## 十一、参考

- [README](../README.md)
- [CHANGELOG](../CHANGELOG.md)
- [CONTRIBUTING](../CONTRIBUTING.md)