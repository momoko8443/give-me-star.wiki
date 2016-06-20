## 目的
为何要使用mock server进行开发？由于连接真实的github api需要公网ip，在还没有公网服务器的情况下，多人开发时会变得十分不便。所以本地使用mock server来模拟github的api就会使初期工作变得比较顺利

## 如何使用
git clone 整个gms的工程，mock server位于项目中mock_server目录下
```
+-Root
 +-mock_server
 +--server.js   //mock server的主js，使用 node server.js运行启动服务，默认端口配在8089
   +-mock_map.json //restful请求路径，和相应返回模拟数据的json文件的对应关系
   +-response      //存放模拟json数据的文件夹，也可以自己配在别的路径下
     +-mock1.json
     +-mock2.json
     +- ...
 +-conf
   +-app.json        //gms项目的配置文件，包括github api的地址
   +-app_mock.json   //当NODE_ENV切换到 dev_mock 时（代码中以process.env.NODE_ENV === 'dev_mock' 为判断条件），gms就会读取这份                   
                       //mock的项目配置，该配置指向了 8089端口的mock server
```
 
  
 


