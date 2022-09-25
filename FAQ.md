# (Tencent server) v12.18, 无法显示天赋推荐

https://github.com/cangzhang/champ-r/issues/215#issuecomment-1257224369


# 移动天赋弹窗

在天赋弹窗里按住英雄角色头像移动鼠标, 即可移动弹窗位置

# 无法拉取出装或天赋

> **v1.3.0+ 版本已解决该问题** 

> 😎 以下两种方式 **任选其一**

1. 对 `unpkg.com`([v1.2.2+](https://github.com/cangzhang/champ-r/releases/tag/v1.2.2)) ~`cdn.jsdelivr.net`(v1.2.1)~ 启用代理
2. 前往「设置」, 开启「使用国内服务器获取数据」选项
<img src="https://user-images.githubusercontent.com/1357073/168810196-a354dc1c-bae8-4bb2-9588-4d96f432c4fb.png" width="300" />


# 一键启动 ChampR + LoL

1. 桌面新建文件 `启动lol.bat`
1. 编辑文件，添加以下内容
> ⚠️**自行替换路径为你的系统中的应用路径**
```
start "" "C:\games\lol-cn\TCLS\Client.exe"
start "" "C:\Programs Files\ChampR\ChampR.exe"
```
3. 双击运行 `启动lol.bat`

# 安装卡在安装进度条

1. 卸载 ChampR
2. 重新安装


# 无法弹出天赋弹窗

1. 检查 ChampR 是否被杀毒软件误杀
1. ChampR 依赖了 powershell, [请确认你的电脑已安装 powershell 并添加到了环境变量中](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.2)


# 第一局游戏可以弹出天赋弹窗, 之后不再出现

打开 LoL 客户端配置项, 关闭**低配机器模式**
![image](https://user-images.githubusercontent.com/1357073/143763246-79c79966-2f23-4f00-9df2-916089950660.png)

