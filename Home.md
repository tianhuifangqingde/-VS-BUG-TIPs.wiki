Welcome to the -VS-BUG-TIPs wiki!
VS　引入dll的方法： 
方法1：配置属性->调试->环境：输入path=包含dll文件的文件夹路径， 注意是包含dll文件的文件夹的路径，而不是dll文件的路径 注意path(空格)=路径、path=(空格)路径、path(空格)=(空格)路径等写法都会导致dll引用失败。
方法2：将dll文件拷贝到生成的.exe所在的文件夹中 
方法3：配置属性->调试->工作目录：包含dll文件的文件夹路径