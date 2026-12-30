![两仪式桌宠 · 雨夜的台阶上，式坐在一把红伞旁。你说，我听着。](cover.png)

<p align="center"><strong>两仪式桌宠</strong>　·　Windows x64　·　v1.0 公测</p>

我把《空之境界》里的两仪式做成了一只桌宠。

这是一个非官方同人作品。

<p align="center"><a href="https://github.com/Zephyr-Shay/Ryougi-Shiki-Desktop-Pet/releases/download/v1.0/Ryougi-Shiki-Desktop-Pet-v1.0-beta-win-x64.zip"><strong>下载 Windows x64 公测包 · v1.0</strong></a>　·　<a href="https://github.com/Zephyr-Shay/Ryougi-Shiki-Desktop-Pet/releases">所有版本</a></p>

## 三种形态

![三种形态实机对照。左为 Pixel 全身像素，中间是 Chibi 抱猫，右为 Typing 举手敲回车。](modes.png)

右键点她，在 **设置 → 外观** 里切换形态。每种形态都能单独调大小。

- **Pixel · 像素**　
- **Chibi · Q 版**　
- **Typing · 打字**　

<p align="center">
  <img src="appearance.png" width="47%" alt="外观设置，可切换形态、调整大小或打开日常画册">
  <img src="album.png" width="47%" alt="日常画册里的窗边落樱，轻点窗外的花枝可以互动">
</p>

画册里有 **59 段动作**，其中 Chibi 35 段，Typing 和 Pixel 各 12 段。全部由gpt生成 在这里感谢CookSleep的gpt_image_playground 链接https://github.com/CookSleep/gpt_image_playground

语音内置 27 句日语台词，支持自由开关，配有中文字幕，离线也能播放。语音由 AI 参考FGO中两仪式（Assassin）的语音合成，

聊天默认离线，使用内置台词。想用 AI 聊天，在 **设置 → 通用 → 聊天设置** 里选择公共 API（限时免费，有每日额度）或个人 API（可能产生费用）。也可以自行安装本机模型。

首次使用时，「获取更新及公告」和「发送使用情况」默认关闭，可在 **设置 → 通用 → 联网偏好** 分别调整。Typing 的按键响应在本机处理，键鼠计数只保存次数。

<details>
<summary>联网时会发送哪些内容？</summary>

使用公共 API 时，LabMem 会将聊天请求转给 DeepSeek。个人 API 会直接连接你选择的服务商。请求可能包含昵称、消息、近期对话和相关记忆。请勿发送密钥或敏感信息。AI 生成的回复可能有误。

开启「发送使用情况」后，桌宠会发送随机安装标识和在线状态，用于统计在线设备。开启「获取更新及公告」后，也会自动查收作者回信与更新公告。
（这样作者可以看到有多少人在用我的作品qwq）
</details>

## 下载校验与升级

<details>
<summary>如何校验 Windows 公测包？</summary>

在下载目录打开 PowerShell，执行以下命令。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\Ryougi-Shiki-Desktop-Pet-v1.0-beta-win-x64.zip').Hash
```

请将输出结果与下面的 v1.0 公测包 SHA-256 校验值逐位比对。

```text
7FE7F982F64048F329AFC768CD73F678F98D238A7568D999885EDAC8E56810CA
```

若不一致，请勿运行。

</details>

<details>
<summary>如何退出桌宠，保留存档升级？</summary>

右键点击系统托盘里的角色图标，选择「退出两仪式桌宠」。备份 `%APPDATA%\LabMem\ShikiDesktopPet`，把新版完整解压到单独的文件夹，再启动新版。

从 0.21.0 起，各版本共用存档。请勿同时运行两个版本，也不要用重置来升级。从更早的版本升级，请在首次启动前阅读包内的《升级说明.txt》。

</details>

## 给我留言

在 **设置 → 关于我们 → 联系作者** 里给我留言，建议留下联系方式，方便我及时回复！
