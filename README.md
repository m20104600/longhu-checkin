# longhu-checkin

龙湖天街每日签到 + Token 滑动续期的青龙脚本归档，含固定设备指纹模块与顶象滑块模块，方便通过青龙「订阅管理」统一拉取更新。

## 文件说明

- `longhu_signin.js`：青龙主脚本（小程序 + APP 双入口签到、30 天 Token 滑动续期、顶象指纹对齐、风控滑块调用）。上游脚本头标注 `cron "10 8 * * *" longhu_signin.js`。
- `longhu_dxrisk.js`：设备指纹签发模块（导出 `issueDxToken({ salt, profile })` 与机型预设），主脚本通过 `require` 直接调用。
- `lhbili/`：第三方滑块求解模块，来自开源项目 [CheerfulChen/longfor-sign](https://github.com/CheerfulChen/longfor-sign)（MIT），逐字节原样引入，详见 `lhbili/README-来源与用法.md`。

## 上游与致谢

- 主脚本与指纹模块来源：[yang7758258/ohhh_QL-Script](https://github.com/yang7758258/ohhh_QL-Script)（`longhu_signin.js`、`longhu_dxrisk.js` 及 `lhbili/solve_once.py`）。
- 本仓库仅做原样归档与订阅分发，不修改原脚本签名与业务逻辑；版权归原作者所有。若上游更新，请优先比对上游仓库。

## 青龙订阅配置（public-repo）

- 仓库地址：`https://github.com/m20104600/longhu-checkin.git`
- 分支：`main`
- 拉取定时示例：`23 5 * * *`（每天凌晨拉取更新，与签到时间错开）
- 白名单（POSIX 正则）：`^longhu_(signin|dxrisk)\.js$|^lhbili/.*\.py$`
- 关闭「自动添加任务」/「自动删除任务」（`autoAddCron=false`、`autoDelCron=false`），避免给依赖模块 `longhu_dxrisk.js` 生成定时。

订阅拉取完成后，脚本位于青龙脚本目录 `m20104600_longhu-checkin_main/` 下，并保留 `lhbili/` 子目录结构。

## 手动添加签到定时

- 名称：`龙湖天街签到`（或自定义）
- 命令：`task m20104600_longhu-checkin_main/longhu_signin.js`
- 定时规则：`10 8 * * *`（北京时间每天 08:10，可按需调整）

## 环境变量（在青龙「环境变量」中配置）

### `longhu_token`（必填）

多行，每行一个账号，支持三种写法：

```text
备注#token#机型
备注#token
token
```

机型可选：`pixel7` / `xiaomi14` / `oneplus12` / `vivo_x100` / `samsung_s24`（省略时脚本自动处理）。

### `longhu_dx`（可选）

设备指纹，多行 `备注#指纹`。填入后优先级高于本地缓存与当场签发；与网页短信登录服务配合使用时，登录与签到使用同一台「设备」指纹。其他可选变量（`longhu_delay`、`longhu_push`、`longhu_dx_profile` 等）见 `longhu_signin.js` 头部说明。

## Python 依赖（可选，用于风控滑块自动求解）

`longhu_signin.js` 调用 `python3 lhbili/solve_once.py` 时依赖：

```bash
pip install opencv-python numpy Pillow requests
```

未安装这些依赖或求解失败时，脚本只输出提示并返回空滑块结果，不会中断整个签到流程；若账号触发风控仍可能签到失败，日志会给出对应错误码说明。

## 声明

仅供个人学习与技术研究使用，请只操作自己有权使用的账号。Token 有效期、滑动续期与风控规则由平台决定，连续停机超 30 天或 Token 被作废后需重新获取。
