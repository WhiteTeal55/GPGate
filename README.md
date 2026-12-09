# GPGate

用一条命令启停 `gpg-agent`、`keyboxd` 和 `scdaemon`，或通过托盘管理。

## 用法

```text
GPGate.exe /s   启动
GPGate.exe /k   终止
GPGate.exe /r   重启
GPGate.exe /t   启动托盘
GPGate.exe /u   清理开机自启设置
GPGate.exe      切换运行状态
```

双击程序可启动托盘模式。命令行退出码：`0` 成功，`1` 失败，`2` 参数错误。程序以当前用户身份运行；管理员身份启动会被拒绝。

终端调用不会阻塞 shell。获取退出码：

```powershell
$p = Start-Process GPGate.exe /s -PassThru; $p.WaitForExit(); $p.ExitCode
```

不要加 `-Wait`，否则会连带等待 `gpg-agent`。

仅支持 Windows 11 x64。`gpgconf.exe` 和 `gpg-connect-agent.exe` 必须位于 `PATH` 中。

## 构建

需要 .NET 11 SDK。可在 VS Code 中运行“构建：两个版本”，或单独构建：

```powershell
# 框架依赖版本（需安装 .NET 11 桌面运行时）
dotnet publish src/GPGate/GPGate.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o publish

# 自包含版本
dotnet publish src/GPGate/GPGate.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -o publish-standalone
```

## 说明

- 启用 `disable-scdaemon` 时，启动会跳过 `scdaemon`。
- 进程状态按进程名判断，不区分用户或登录会话；同一时间只执行一个操作。
- 开机自启使用 HKCU Run。卸载前退出托盘并运行 `GPGate.exe /u` 清理设置；日志文件不会删除。
- 日志位于 `%TEMP%\GPGate\gpgate.log`，超过 512 KB 后轮转为 `.old`。

## 图标与许可

图标派生自 GnuPG 官方 artwork，采用 CC BY-SA 4.0；改动说明见 [src\GPGate\Assets\README.md](src\GPGate\Assets\README.md) 。

代码采用 MIT 许可，见 [LICENSE](LICENSE) 。本项目与 GnuPG 项目无隶属关系。
