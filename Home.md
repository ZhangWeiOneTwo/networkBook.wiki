Welcome to the networkBook wiki!
# CTNetwork是对AFNetworking3.0进行的第二次封装，为了符合自己的业务逻辑而设计。
* 下面就是我对CTNetwork的理解，通过对CTNetwork的理解我个人认为存在优缺点，这仅是我个人观点；
> 优点：此次封装对数据进行了缓存，同时简单了在具体类中调时，只需要创建和初始化请求数据模型类，通过类方法调用数据请求，大大简化业务类的代码量；
> 缺点：多了请求数据模型这无形中就多出了2个类文件，这就导致如果请求接口为N，那么就多出2N个类文件，然而这个类的请求数据模型无非是想实现传入数据Param参数，那么我们直接传入Param就可以完全代替这个请求数据模型；protocol协议我们可以单独抽出来独立的类，没必要写在类中；
* CTNetwork分为三部分：数据模型网络请求的基类（ApiObject）、网络请求CTApiRequest、数据返回（CTApiResult为所有数据模型的基类）。
## CTApiObject为所有数据模型网络请求的基类
* 请求数据模型（ApiObject为所有数据模型网络请求的基类），子类需要遵守CTApiObjectDelegate协议设定对应的网络请求参数；
* CTApiObject很多属性来服务于网络请求，例如：超时时间（timeout）、是否缓存数据（cache）、是否刷新请求（refresh即取消之前的请求、是否持久化存储本次请求数据（isSave）、网络请求的参数列表（args这是一个字典类型、file_args：这是一个数组类型）、delegate（代理属性）；
* 初始化方法：delegate对象、modelClass CTApiResult的子类（且此子类需要遵守CTApiResultDelegate协议）最后return apiObject实例；
> - (instancetype)initWithDelegate:(id<CTApiRequestDelegate>)delegate registerModelClass:(nullable Class)modelClass;
* 网络请求完成后的回调，在这个方法内部完成CTApiResult的创建、赋值，以及ApiRequestDelegate的调用；apiResult接下来我们要讲的返回数据模型。
* 网络请求失败回调
> - (void)requestError:(NSError *)err;
* 服务器地址
> - (NSString *)apiBaseUrl;
* 接口名称
> - (NSString *)apiMethod;
* HTTPHeader参数
> - (NSDictionary *)apiHttpHeader;
* ApiRequestDelegate接下来会讲到
## CTApiResult为所有数据模型的基类
 * 子类需要遵守CTApiResultDelegate协议，服务器端返回json数据结构标准:    
    {
        msg:
        code:
        data:{}
    }
 * CTApiResult的子类在CTApiResultDelegate相关协议中针对具体业务直接解析data数据即可；

* CTApiResult类包含属性：msg（提示信息）、code（请求状态）、success（请求成功） 、data（返回数据）；
### 解析返回数据方法如下：
* ApiObject调用，解析msg,code，针对（dic 服务器返回的数据）解析完成后的数据模型；
> - (id)resultParse:(NSDictionary *)dic;
* ApiResult子类数据模型解析方法，针对data 服务器返回数据的data部分 类型可能是array/dictionary； @return 解析完成后的子类数据模型；
> - (CTApiResult *)modelParse:(id)data;
* msg指的是服务器返回的提示信息、code 指服务器返回的code码，例如：成功返回数据是200，报错404；data就是我真正返回的数据；
## CTApiRequest此类是真正发送请求的（网络请求），CTApiRequest大致分为四个请求方法和一个文件上传方法：
1. post请求：
> + (NSURLSessionTask *)postWith:(nonnull CTApiObject *)obj;
2. get请求：
> + (NSURLSessionTask *)getWith:(nonnull CTApiObject *)obj;
3. put请求：
> + (NSURLSessionTask *)putWith:(nonnull CTApiObject *)obj;
4. delete请求：
> + (NSURLSessionTask *)deleteWith:(nonnull CTApiObject *)obj;
5. 上传文件方法（例如：图片、视频）：
> + (NSURLSessionTask *)uploadFilesWith:(nonnull CTApiObject *)obj  name:(NSString *)name;
## CTApiRequestDelegate协议
* CTApiRequest在当前类发起请求时，当前类必须遵守CTApiRequestDelegate协议，同时CTApiObject的子类也必须遵守CTApiObjectDelegate，通过CTApiObject的子类获取URL（获取服务器地址）、获取http头部请求参数、获取接口名称；
* 分别使用的方法如下：
> - (NSString *)getBaseUrl;
> - (NSDictionary *)getHttpHeader;
> - (nonnull NSString *)getMethod;
* 当然如果服务器域名、token统一，baseUrl和http头部都可以在父类CTApiObject中完成，CTApiObject子类只需实现getMethod方法即可；
* 当请求发送后，服务端返回数据由CTApiRequestDelegate协议完成，例如：请求成功、请求完成，服务器有数据返回，但是返回的状态码是错误状态、请求错误；方法分别如下：
> - (void)requestFinished_SuccessWith:(CTApiObject *)api result:(CTApiResult *)res;
> - (void)requestFinished_FailureWith:(CTApiObject *)api result:(CTApiResult *)res;
> - (void)requestErrorWith:(CTApiObject *)api error:(NSError *)err;
* 当一个类中存在多个请求接口时，我们通过对象api返回对象进行区分，res为返回解析后的数据模型（model);
* err为请求报错直接返回报错信息；





