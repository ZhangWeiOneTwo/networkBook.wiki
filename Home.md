Welcome to the networkBook wiki!
# network是对AFNetworking3.0进行的第二次封装，为了符合自己的业务逻辑而设计。
*network分为三部分：数据模型、网络请求、数据返回。
# 数据模型:
*数据模型主要是所有数据model的基本类，所有的数据model都机遇这个类CTApiObject，子类需要遵守ApiObjectDelegate协议设定对应的网络请求参数。