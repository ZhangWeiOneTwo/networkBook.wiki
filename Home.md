Welcome to the networkBook wiki!
# network是对AFNetworking3.0进行的第二次封装，为了符合自己的业务逻辑而设计。
* network分为三部分：数据模型网络请求的基类（ApiObject）、网络请求CTApiRequest、数据返回（CTApiResult为所有数据模型的基类）。
##  ApiObject为所有数据模型网络请求的基类:
* 请求数据模型（ApiObject为所有数据模型网络请求的基类），子类需要遵守ApiObjectDelegate协议设定对应的网络请求参数；
* CTApiObject很多属性来服务于网络请求，例如：超时时间（timeout）、是否缓存数据（cache）、是否刷新请求（refresh即取消之前的请求、是否持久化存储本次请求数据（isSave）、网络请求的参数列表（args这是一个字典类型、file_args：这是一个数组类型）、delegate（代理属性）；
* 初始化方法：delegate对象、modelClass ApiResult的子类（且此子类需要遵守ApiResultDelegate协议）最后return apiObject实例；
> - (instancetype)initWithDelegate:(id<CTApiRequestDelegate>)delegate registerModelClass:(nullable Class)modelClass;
* 网络请求完成后的回调，在这个方法内部完成apiResult的创建、赋值，以及ApiRequestDelegate的调用；apiResult接下来我们要讲的返回数据模型。
##  CTApiResult为所有数据模型的基类
 * 子类需要遵守CTApiResultDelegate协议，服务器端返回json数据结构标准:    
    {
        msg:
        code:
        data:{}
    }
 CTApiResult的子类在CTApiResultDelegate相关协议中针对具体业务直接解析data数据即可