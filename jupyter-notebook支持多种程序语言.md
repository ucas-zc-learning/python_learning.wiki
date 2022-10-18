**1.支持C++语言**  
->Windows下安装Linux子系统（C++ kernel仅支持Linux和macOS，故需要在Windows下安装Linux子系统）  
1）启用WSL（Windows Subsystem for Linux）功能：按下“Windows + X”，选择Windows PowerShell(管理员)  
![image](https://user-images.githubusercontent.com/111267568/196370381-46b53f32-d954-479e-b8cf-7f823531d3d0.png)  
然后在PowerShell中输入以下命令：```Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux```  
![image](https://user-images.githubusercontent.com/111267568/196370640-cc16d7be-145b-43cd-bec2-305e136b9d51.png)  
出现提示后重启计算机
2）安装Linux发行版本  
可以直接在Microsoft Store中下载安装Linux（Windows需要 16215 之后的版本），打开Microsoft Store搜索Linux，可以看到Windows提供了可以在Windows上运行的Linux  

  
