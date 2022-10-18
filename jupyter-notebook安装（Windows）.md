1.准备python编译环境（python3.3版本及以上）；  
![1666061001005](https://user-images.githubusercontent.com/111267568/196323353-e6cb2715-5b5a-48d1-81d0-9ae68198092b.png)  
2.打开cmd，输入```pip3 install jupyter```安装；  
![1666061054052](https://user-images.githubusercontent.com/111267568/196323482-056bc02f-b3a7-4878-99f3-3f9d571386bf.png)  
3.启动jupyter；  
->cmd中输入```jupyter notebook```；  
![1666061587779](https://user-images.githubusercontent.com/111267568/196324711-ec63276e-fd13-49d0-af5e-b531b23c89e7.png)  
->默认浏览器会打开Jupyter Notebook窗口，说明Jupyter Notebook安装成功；  
![1666062861318](https://user-images.githubusercontent.com/111267568/196327197-ca52b506-e41c-4f49-9e6f-b7c29b18b09e.png)   
4.配置jupyter notebook；  
->cmd中输入```jupyter notebook --generate-config```  
![1666062785711](https://user-images.githubusercontent.com/111267568/196327043-4d8c4670-1f76-40ad-81d2-84dafbf33e98.png)  
->按照上面给出的路径打开相关的配置文件，找到```#c.NotebookApp.notebook_dir = ''```这行配置，将其修改为```c.NotebookApp.notebook_dir = 'E:\chzha\file\notebook'```，具体的目录根据自己进行创建；  
->配置文件修改完成后，以后在jupyter notebook中写的代码都会保存在该目录下。现在重新启动jupyter notebook，就进入了新的工作目录。  
![1666074738848](https://user-images.githubusercontent.com/111267568/196353152-73791ad2-b333-45b0-855f-7b96fe46a92e.png)
 
