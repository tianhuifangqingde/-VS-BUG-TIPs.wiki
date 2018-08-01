Welcome to the -VS-BUG-TIPs wiki!
VS　引入dll的方法： 
方法1：配置属性->调试->环境：输入path=包含dll文件的文件夹路径， 注意是包含dll文件的文件夹的路径，而不是dll文件的路径 注意path(空格)=路径、path=(空格)路径、path(空格)=(空格)路径等写法都会导致dll引用失败。
方法2：将dll文件拷贝到生成的.exe所在的文件夹中 
方法3：配置属性->调试->工作目录：包含dll文件的文件夹路径


C2672	“std::invoke”: 未找到匹配的重载函数	HelloDrone	d:\vs2017\vc\tools\msvc\14.10.25017\include\thr\xthread	240
是因为thread()里使用了指针，所以对变量应该加std::ref().如下：
std::thread t(get_image, request0, path, request1, path1, request2, number1, sign, std::ref(Posistion_expect), std::ref(pos_filter),std::ref(pos_init), std::ref(x_control), std::ref(y_control), std::ref(high_control), w1, w2, b1, b2); 
