**1.支持C++语言**  
->**Windows下安装Linux子系统**（C++ kernel仅支持Linux和macOS，故需要在Windows下安装Linux子系统）  
1）启用WSL（Windows Subsystem for Linux）功能：按下“Windows + X”，选择Windows PowerShell(管理员)  
![image](https://user-images.githubusercontent.com/111267568/196370381-46b53f32-d954-479e-b8cf-7f823531d3d0.png)  
然后在PowerShell中输入以下命令：```Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux```  
![image](https://user-images.githubusercontent.com/111267568/196370640-cc16d7be-145b-43cd-bec2-305e136b9d51.png)  
出现提示后重启计算机
2）安装Linux发行版本  
可以直接在Microsoft Store中下载安装Linux（Windows需要 16215 之后的版本），打开Microsoft Store搜索Linux，可以看到Windows提供了可以在Windows上运行的Linux  
![image](https://user-images.githubusercontent.com/111267568/196372014-b9b62b21-b7e8-4258-b268-78bf0f0b24ce.png)
这里我们选择的是Ubuntu进行安装  
3）初始化Linux  
安装完成后可以在```开始```菜单的```最近添加```中找到Ubuntu  
![image](https://user-images.githubusercontent.com/111267568/196372868-9f8258c8-da79-4b6c-b427-be8ea5368bd7.png)  
第一次打开Ubuntu时，会提示你创建新的用户账户和密码。这个用户账户只是普通的非管理员用户，如果要提升权限，需要使用sudo命令（首次打开设置root密码```sudo passwd root```）  
![image](https://user-images.githubusercontent.com/111267568/196373496-34e80efb-2998-4682-a160-7f5f1964d252.png)  
设置完成后可以通过开始菜单的Ubuntu图标打开系统，或者通过命令提示符或者“运行” 输入bash命令来进入Linux系统（两种方法进入的根目录不一样，使用Ubuntu图标则当前路径是Linux系统的用户路径，使用bash命令则根目录为/mnt/c/Users/用户名。/mnt/路径是Linux系统挂载的Windows盘符。也就是说可以通过Linux命令直接访问Windows和Linux系统中的文件），除了bash命令，还可以使用wsl或ubuntu（因为当前安装的是Ubuntu，如果安装其他的系统，则改为该系统名称）命令启动Linux系统  
->**Linux子系统中安装anaconda**  
![image](https://user-images.githubusercontent.com/111267568/196376630-778deb12-e254-46b8-a2a8-5dacbaf2019b.png)




  
