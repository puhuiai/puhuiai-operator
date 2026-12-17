# 普惠AI智能体操作员 · PuhuiOperator

**一句话把活派出去：拆步骤 → 派给本机智能体执行 → 换人独立验收 → 出交付单。**

免费使用（非开源） · Windows 10 / 11 x64 · 免管理员权限 · 数据留在本机

PuhuiOperator is a free Windows desktop "agent operator": you give one plain-language task, it breaks it into steps, dispatches each step to an agent already installed on this machine, has a different agent verify the result, and produces a delivery sheet. Runs locally; data stays on your machine.

## 下载

| 入口 | 链接 | 说明 |
|---|---|---|
| 国内直链（推荐） | <https://puhuiai.com.cn/api/apps/puhui-operator/download> | 走普惠AI 应用商店下载通道 |
| GitHub 备份 | [PuhuiOperator_Setup_v4.0.0.exe](https://github.com/puhuiai/puhuiai-operator/releases/download/puhui-operator-4.0.0-windows/PuhuiOperator_Setup_v4.0.0.exe) | 与直链同一文件 |
| 全部版本 | <https://github.com/puhuiai/puhuiai-operator/releases> | 含校验文件 SHA256SUMS |
| 应用商店 | <https://puhuiai.com.cn/store> | 版本号与更新记录 |

```
文件名    PuhuiOperator_Setup_v4.0.0.exe
大小      22,323,002 字节
SHA-256   63c771a6be81f4beacb72c625515e92e7b7ad75b101ab196cc07661b738ccebc
```

校验：`Get-FileHash .\PuhuiOperator_Setup_v4.0.0.exe -Algorithm SHA256`，与上面一致再用。安装包未做代码签名，Windows 可能提示“未知发布者”：点 **更多信息 → 仍要运行**。

## 它做什么

- **接一句话任务**：拆成有序步骤（上游不通过不往下走），并写明每步交给谁、怎么算过。
- **派给本机智能体**：用「能力卡」描述每个智能体擅长什么、输入输出是什么、怎么验收；没实测通过的能力卡不会被调度。
- **换人验收**：执行的智能体不给自己判卷，由另一个验收环节按判据逐条核对；不合格就退回重做。
- **出交付单**：每一步的输入、产出、验收结果留档，任务可以断点续跑，跑通的流程沉淀成模板复用。
- **需要人点的地方**：半自动步骤会生成一份操作单，照着做完把产物交回来再验收。

## 怎么装

1. 下载 `PuhuiOperator_Setup_v4.0.0.exe`，双击运行。
2. 若弹出“Windows 已保护你的电脑”，点 **更多信息 → 仍要运行**。
3. 装到 `%LOCALAPPDATA%\Programs\PuhuiOperator`，只影响当前用户，**不需要管理员权限**。
4. 装完双击桌面的「普惠AI智能体操作员」，自动打开内置操作界面（只监听本机 127.0.0.1）。
5. 卸载：开始菜单 →「普惠AI智能体操作员」→「卸载」，或系统设置里的应用列表。

## 这一版（v4.0.0）

- **首个 Windows 安装包**：自带 Python 运行时，无需另装环境，断网也能装。
- **内置操作界面**：装完桌面/开始菜单都有快捷方式，双击直接打开。
- **按用户目录安装**：写 `%LOCALAPPDATA%`，不需要管理员权限。
- **卸载干净**：卸载时移除程序文件、快捷方式与注册表项。

## 系统要求

Windows 10 / 11 x64。建议本机已装至少一个可用的命令行或桌面智能体；不需要另装 Python。

## 声明

闭源专有软件，个人与企业内部免费使用；授权与限制见 [LICENSE](LICENSE)。
