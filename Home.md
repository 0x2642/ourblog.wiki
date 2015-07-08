Welcome to the ourblog wiki!

# 数据结构
* [user](/0x2642/ourblog/wiki/user)
* post
 * postLog
* tags

# 页面构成
* home page
* list page
* about page
* post page
* other pages
 * login
 * admin

# 程序结构
* controllers
    controllers负责处理业务逻辑，所有的get,post回调函数都在controllers中，按照业务职能进行统一管理。
* dao
    dao采用mongoose实现与底层mongodb的数据连接与其他操作
* model
    各种Schame原型
    所有的入口为index文件，引用的时候只需要require('../xxx/index').{Your Class}即可
