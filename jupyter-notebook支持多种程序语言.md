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
->**Linux子系统中安装Miniconda**  
执行下面指令：  
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```  
![image](https://user-images.githubusercontent.com/111267568/196834253-e6c913ba-52bb-4d7c-bd23-93b2f5fefc40.png)  
执行Miniconda3-latest-Linux-x86_64.sh：  
```
bash Miniconda3-latest-Linux-x86_64.sh
```  
![image](https://user-images.githubusercontent.com/111267568/196835625-72687d7d-7378-4e39-bb21-e4ae9ac1b953.png)  
这里出现的是License agreement，一直按```enter```进行阅读，最后输入```yes```确认  
![image](https://user-images.githubusercontent.com/111267568/196835521-dd145654-0baa-4089-af09-3a543066e0bb.png)  
接着输入```enter```（要改路径自行修改）    
![image](https://user-images.githubusercontent.com/111267568/196836055-1854cb96-2245-46f3-9e80-e00b611b88b1.png)  
再输入```yes```进行初始化  
![image](https://user-images.githubusercontent.com/111267568/196836343-7a60fe03-d35f-4130-9944-ed093af3e67c.png)  
安装完成，重启Ubuntu，会发现原来的用户名前面有一个（base），说明安装成功。  
->**安装 Jupyter notebook**  
```
conda install jupyter
```  
安装完成后不会像Windows系统下那样会自动弹出界面，需要手动复制```http://localhost:xxxx/xxx```这行去浏览器进行打开，到此，jupyter安装完成了。  
->**安装 xeus-cling**  
```
conda install xeus-cling -c conda-forge
```  




  
