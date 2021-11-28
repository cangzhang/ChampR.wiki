# 一键启动 ChampR + WeGame/LOL

1. 桌面新建文件 `启动lol.bat`
1. 编辑文件，添加以下内容
> ⚠️**自行替换路径为你的系统中的应用路径**
```
start "" "C:\games\WeGameLauncher\launcher.exe" 
start "" "C:\Programs Files\ChampR\ChampR.exe"
```
如果你需要直接启动 lol 客户端，向以上文件中添加以下内容：
```
start "" "C:\games\lol-cn\TCLS\Client.exe"
```
3. 双击运行 `启动lol.bat`

# 安装卡在安装进度条

1.卸载 ChampR
2. 重新安装


# 无法弹出天赋弹窗

ChampR 依赖了 powershell, [请确认你的电脑已安装 powershell 并添加到了环境变量中](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.2)


# 第一次游戏可以弹出天赋弹窗, 之后不再出现

打开 LoL 客户端配置项, 关闭**低配机器模式**
![image](https://user-images.githubusercontent.com/1357073/143763246-79c79966-2f23-4f00-9df2-916089950660.png)

