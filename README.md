# 使用说明（`Cookie` 抓取 + [cron-job.org](https://cron-job.org) + `GitHub Actions`）

本文件分为两部分：先手动抓取 `Cookie`，再通过 [cron-job.org](https://cron-job.org) 定时触发 `GitHub Actions` 自动运行签到任务。

## 一、抓取 `Cookie` 流程

`Cookie` 是签到请求的身份凭证，需要先手动抓包获取，才能在 `Actions` 中使用。  
具体教程点击跳转：[教程](https://github.com/Gentlesprite/NZ_Helper_Sign/issues/1)。

1. 准备抓包工具：苹果设备推荐使用 `Stream`，电脑端推荐使用 `Burp Suite`，安卓用户请自行寻找可用的抓包工具。
2. 打开逆战助手，**登录需要签到的账号**。
3. 进入签到页面，**第一次使用需要手动绑定好大区和角色**；版本福利活动同样需要绑定大区，并且**游戏每次版本更新后，都要手动进入一次版本福利活动重新绑定大区**，否则版本福利部分会不可用。
   - 绑定大区只是页面上的操作，**不会改变 `Cookie`，无需因此重新抓包或更新 `COOKIES`**。
4. 开启抓包，在签到页面**手动点击一次签到**。
5. 在抓包工具中找到这次签到请求，复制请求头 `Headers` 中完整的 `Cookie` 值即可，无需抓取其他请求。
   - 只复制 `Cookie` 的值，不要带上 `Cookie:` 字段名，也不要带首尾引号和多余空格。
6. 保存好这段内容，在后面配置 `COOKIES` 时使用。

提示：改密码后需要重新抓取 `Cookie`，理论上只要不改密码，`Cookie` 基本不会失效。

## 二、必读：请先 `Fork`，不要直接引用上游

**本项目的 `Actions` 只能在你自己 `Fork` 出来的仓库里运行，严禁以任何形式直接引用上游仓库的 `Action` 或工作流。**

错误的用法（**禁止**）：

```yaml
# 错误示例：直接引用上游仓库的工作流。
jobs:
  sign:
    uses: Gentlesprite/nz_helper_auto_sign/.github/workflows/sign.yml@main
```

```yaml
# 错误示例：直接引用上游仓库的 Action。
steps:
  - uses: Gentlesprite/nz_helper_auto_sign@main
```

原因说明：

- 通过 `uses: 上游仓库@分支` 这种方式调用时，所有调用方的运行记录、流量和 `Actions` 用量都会被统计到上游仓库名下。
- 一旦下游用户数量变多，上游仓库会因用量异常被 `GitHub` 判定为滥用 `Actions` 服务，进而被限流、封禁工作流，甚至直接封禁整个仓库和账号。
- 这类封禁会波及所有使用者，导致所有人都无法继续更新和使用。

正确的用法：

- 点击仓库右上角的 `Fork`，把仓库复制到你自己的账号下。
- 在你自己的仓库里启用并运行 `Actions`，此时消耗的 `Actions` 时长计入你自己的账号额度，与上游仓库完全无关。
- 你仓库里的 `Actions` 运行结果、日志、`Secrets` 也只有你自己可见。

除上述要求外，以下行为同样一律禁止：

- 在自己的工作流中通过 `uses:` 引用本仓库或作者其他仓库的 `Action`、可复用工作流。
- 把 `Actions` 用量转嫁给上游，包括但不限于共用 `Token`、共用账号、集中代跑、对外提供代签服务。
- 使用多个账号批量 `Fork` 后同时运行，制造异常用量。
- 将 `Cookie` 等隐私信息提交到仓库或公开渠道。

违反上述约定导致上游仓库被封禁的，所有使用者都将无法继续使用本项目。

## 三、使用步骤

### 1. `Fork` 仓库

进入本仓库页面，点击右上角 `Fork` -> `Create fork`，仓库名可随意填写，建议勾选 `Copy the main branch only`。

### 2. 启用 `Actions`

`Fork` 后的仓库默认会禁用 `Actions`，需要手动开启：

1. 打开你自己的仓库，进入 `Actions` 页面。
2. 点击 `I understand my workflows, go ahead and enable them`。
3. 在左侧列表中找到 `Sign` 工作流。

### 3. 配置 `Secrets`

进入 `Settings` -> `Secrets and variables` -> `Actions` -> `New repository secret`，添加以下内容。

其中 `COOKIES` 为必填，`PUSH_KEY` 为**选填**，不需要微信推送时**可以不填**，只配置 `COOKIES` 也能正常自动签到。

| 名称 | 是否必填 | 说明 |
| :--- | :--- | :--- |
| `COOKIES` | 必填 | 逆战助手的 `Cookie`，按「一、抓取 `Cookie` 流程」获取，缺失时程序会直接退出。 |
| `PUSH_KEY` | **选填** | 微信推送密钥，用于把签到结果推送到微信，不填则只记录日志、不做推送。 |

需要微信推送时，按以下步骤获取 `PUSH_KEY`：

1. 打开 [https://sct.ftqq.com/](https://sct.ftqq.com/)，使用微信扫码登录。
2. 在 `SendKey` 页面复制你的推送密钥。
3. 按页面提示完成微信侧的消息接收绑定，否则收不到推送。
4. 把复制到的密钥填入 `PUSH_KEY`。

注意：

- `Secrets` 的值一旦保存就无法再次查看，只能覆盖修改。
- 不要把 `Cookie` 明文写进代码、日志或 `Issue` 中，否则账号有被盗用的风险。
- 签到失败时优先检查 `COOKIES` 是否失效，失效时按「一、抓取 `Cookie` 流程」重新获取并覆盖即可。

### 4. 手动运行一次

进入 `Actions` -> `Sign` -> `Run workflow` -> `Run workflow`，确认日志中签到成功后再交给 [cron-job.org](https://cron-job.org) 定时触发。

### 5. 自动运行

> [!IMPORTANT]
> `GitHub Actions` 的 `schedule` 触发器在高负载时会延迟数小时甚至跳过运行，无法保证每天准时签到。   
> 本项目已移除 `schedule`，改用免费的 [cron-job.org](https://cron-job.org) 通过 `API` 精确触发 `workflow_dispatch`。

#### 5.1 创建 `GitHub` 细粒度 `Token`

1. 打开 [https://github.com/settings/personal-access-tokens](https://github.com/settings/personal-access-tokens)。
2. 点击 `Generate new token` -> `Fine-grained token`。
3. 按下面填写：

| 字段 | 值 |
| :--- | :--- |
| `Token name` | `cron-sign-dispatch` |
| `Expiration` | 选 `No expiration` |
| `Resource owner` | 选你的用户名 |
| `Repository access` | 选 `Only select repositories`，勾选你 `Fork` 出来的仓库 |

4. 下拉到 `Permissions`，找到 `Actions` 设为 `Read and write`，其他权限全部保持 `No access`。
5. 点击 `Generate token`，**立刻复制保存**，页面关闭后无法再次查看。

该 `Token` 只能触发你指定仓库的 `Actions`，无法读写代码或其他仓库。

#### 5.2 配置 [cron-job.org](https://cron-job.org)

> [!TIP]
> 网站右上角可切换为中文，以下按中文界面说明。

1. 打开 [https://cron-job.org](https://cron-job.org)，注册并登录，左侧栏为 `仪表板`、`计划任务`、`状态页面`、`统计`、`设置`。
2. 进入 `计划任务` 新增任务，在 `常见` 页签按下面填写：

| 字段     | 值                                                                                    |
|:-------|:-------------------------------------------------------------------------------------|
| `标题`   | `NZ Helper Sign`                                                                     |
| `网址*`  | `https://api.github.com/repos/<你的用户名>/<你的仓库名>/actions/workflows/sign.yml/dispatches` |
| `时区`   | 选 `Asia/Shanghai`                                                                    |
| `运行计划` | 每天 `23:31`，建议避开 `0` 分                                                                |

3. 点击 `进阶`，按下面填写：

| 字段 | 值 |
| :--- | :--- |
| `时区` | `Asia/Shanghai` |
| `请求方法` | `POST` |
| `标头` | 见下方表格 |
| `请求主体` | 见下方代码块 |

`标头`：

| 名称 | 值 |
| :--- | :--- |
| `Accept` | `application/vnd.github+json` |
| `Authorization` | `Bearer 申请的Token` |
| `X-GitHub-Api-Version` | `2022-11-28` |
| `Content-Type` | `application/json` |

`请求主体`：

```json
{"ref":"main"}
```

4. 点击 `通知`，开启 `由于失败次数太多，计划任务将被停用`。
5. 点击 `保存`，在任务列表点 `测试运行` 测试，返回 `204 No Content` 代表成功。
6. 打开你仓库的 `Actions` 页面，若出现一条新的手动运行记录且签到成功，说明配置完成。

## 四、定时任务注意事项

- `Token` 权限：`Actions: Read and write`。
- `Request body`：

```json
{"ref":"main"}
```

- 默认分支不是 `main` 时，把 `main` 改成实际分支名。
- `Token` 到期后收到 `401`，重新创建 `Token` 并更新 `Authorization` 头。
- 浏览器直接访问 `API` 提示 `API rate limit exceeded` 属正常，不影响 [cron-job.org](https://cron-job.org) 的 `POST` 请求。

## 五、同步上游更新

以下情况**必须**同步，否则会因为活动 `ID` 变化导致签到失败：

- **每月月初**：签到活动会随月份更新，月初请务必同步一次。
- **版本福利活动结束时**：版本福利配置需要更新，活动结束后请同步一次。
- 上游修复问题或新增功能时。

上游会及时跟进这些更新，如果你配置了微信推送，活动结束时会收到推送提示。

同步步骤：

1. 打开你自己仓库首页，点击 `Sync fork`。
2. 点击 `Update branch` 确认同步。
3. 若改动与你的本地修改冲突，请选择 `Discard commits` 丢弃你的改动，或自行解决冲突后再同步。

同步只会更新代码文件，不会影响你已经配置好的 `Secrets`。

## 六、常见问题

**`Actions` 页面提示工作流被禁用。**
多为长时间无活动导致，点击 `Enable workflow` 重新启用即可。

**日志提示"没有找到 `COOKIES`，请配置环境变量"。**
`COOKIES` 未配置或名称拼写错误，请检查 `Secrets` 名称与工作流中的引用是否一致。

**[cron-job.org](https://cron-job.org) 触发后 `Actions` 没有新运行记录。**
依次检查：`Token` 是否过期、`Actions` 权限是否为 `Read and write`、`URL` 中的用户名和仓库名是否正确、`Request body` 是否为合法 `JSON`、默认分支名是否为 `main`。

**同步上游后 `Actions` 报错。**
先确认 `requirements.txt` 依赖是否安装成功，再检查 `config.py` 中的活动配置是否已过期。

## 七、支持作者

![image](https://github.com/Gentlesprite/Telegram_Restricted_Media_Downloader/blob/main/res/pay.png)
