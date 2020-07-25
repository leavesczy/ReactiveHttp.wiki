在很久很久以前（其实也就去年），我先后写过两篇文章，均是在向读者介绍我是如何一步步来封装一个网络请求框架的，可以分别看做是 1.0 和 2.0 版本。而在技术开发世界，开发者追随的技术领域和开发思想也是在不断变化，而当时的文章所介绍的内容在现在看来也是有点跟不上时代了，这也促使我来写此篇文章，即 3.0 版本

- [一步步封装实现自己的网络请求框架 1.0](https://juejin.im/post/5c56901de51d45016064b0db)
- [一步步封装实现自己的网络请求框架 2.0](https://juejin.im/post/5cfdb1bee51d4550bf1ae832)
- [一步步封装实现自己的网络请求框架 3.0](https://github.com/leavesC/ReactiveHttp)

#### 一、前言

1.0 版本是以 **Java + RxJava + Retrofit + Jetpack** 作为基础组件来构建一个网络请求框架的，而 2.0 版本是以 **Kotlin + RxJava +  Retrofit + Jetpack** 作为基础组件。可以看到，2.0 版本主要的变化点之一是在于开发语言的变化，依赖于 Kotlin 语言的简洁性和强大的语意表达力，使得整个网络请求库更加得短小精悍。而发展到现在，RxJava 的存在感和存在意义在我看来也是已经在逐渐减弱中了，因为此时 Kotlin 协程出现了：[kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines)

协程这个概念已经出现很多年了，但 Kotlin 协程是在这两年才发布了 release 版本，协程的意义不是本篇文章所应该探讨的，但如果你能多去了解协程能给我们带来的开发效益，我相信你是会喜欢上它的

> 此处忍不住想贴一篇文章链接，即我之前翻译 kotlin 协程的官方中文文档：[【译】kotlin 协程官方文档（1）-协程基础（Coroutine Basics）](https://juejin.im/post/5e760f8cf265da57187c7135#comment)  在文章的评论区中和一位读者先后讨论了很多，谁对谁错不重要，我主要是觉得这位读者真的蛮认真的，作为一位博客作者，能收到读者的意见反馈我是十分开心的，希望本篇文章的读者也能给我一些反馈哈

闲话说完，这里先贴上**一步步封装实现自己的网络请求框架 3.0 版本**的 GitHub 链接：[ReactiveHttp]( https://github.com/leavesC/ReactiveHttp)

3.0 版本的实现基础已更新为了 **Kotlin + Kotlin 协程 +  Retrofit + Jetpack** ，且已托管到 [jitpack.io](https://jitpack.io/#leavesC/ReactiveHttp)，方便使用者直接远程依赖导入

```groovy
  allprojects {
   	repositories {
       maven { url 'https://jitpack.io' }
    }
  }
	
  dependencies {
      implementation 'com.github.leavesC:ReactiveHttp:0.0.13'
  }
```

ReactiveHttp 目前已经在我公司的项目上稳定运行了半年多了，在使用过程中我也是在逐步优化并使其能够更加适用于外部不同环境的需求，到目前为止我觉得是已经足够稳定了，希望读者能够喜欢

#### 二、能给你带来什么和不能带来什么

这里先来介绍下 ReactiveHttp 能够给你带来什么

- 更现代化的技术栈。Kotlin + Jetpack + Retrofit 现在应该是大多数 Android 开发者的最基础组件了，Kotlin 协程可能会相对比较少人接触，但我觉得协程也是未来的主流方向，毕竟连 Retrofit 也支持 Kotlin 协程了。本库会更加符合大多数开发者的现实需求
- 极简的设计理念。ReactiveHttp 目前仅包含十五个 Kotlin 文件，设计上遵循**约定大于配置**的理念，且大多数配置项都可以通过函数复写的形式来进行自定义
- 提供了将网络请求事件和 ViewModel、LifecycleOwner 相绑定的入口，从而可以做到在网络请求的过程中自动完成 showLoading、dismissLoading、showToast 等行为，且提供了入口交由外部使用者来自定义各种行为操作。和 ViewModel、LifecycleOwner 相绑定的最大好处之一就是可以避免内存泄露
- 丰富的回调事件。进行网络请求 Callback 自然是必不可少，ReactiveHttp 提供了丰富的事件回调：**onStart、onSuccess、onSuccessIO、onFail、onCancelled、onFinally** 等，看：[BaseRequestCallback](https://github.com/leavesC/ReactiveHttp/blob/kotlin_coroutines_jetpack/core/src/main/java/github/leavesc/reactivehttp/callback/BaseRequestCallback.kt) ，你只需要按需复写你需要的回调函数即可，但也不要求强制实现
- 支持两个、三个接口同时并发请求，并在网络请求成功时同时进行数据回调
- 低约束力的引用成本。ReactiveHttp 本身不会强制要求外部必须继承于任何 `ViewModel` 或者是 `Activity/Fragment`，外部只要通过实现 `IUIActionEventObserver`、`IViewModelActionEvent` 两个接口即可享受 ReactiveHttp 带来的各个益处。当然，如果你不需要 ReactiveHttp 的各个自动化配置行为的话，也可以不实现任何接口

ReactiveHttp 不能带给你什么

- ReactiveHttp 本身的应用领域是专注于接口请求的，本身并没有提供文件下载、文件上传等功能
- 还没想到

#### 三、需求假设

这里通过假设一个需求，来逐步介绍用 ReactiveHttp 可以怎么来实现这么一个需求。假设现在需要实现一个天气预报 App，在选择了省市地区后跳转到天气详情页。在这个过程中，我们需要先后向服务器请求多个接口：

1. 先完成具体省市区的选择，即需要先后联网获取省份列表、城市列表、地区列表。选择完成后则跳转到天气详情页
2. 天气详情页根据选中的 areaCode 联网获取当地的天气详情信息

在这个过程中，我们希望使用的网络请求框架能够为我们提供以下的特性：

1. 在网络请求成功时能直接拿到目标数据 data，而不包含冗余的外部包装类 HttpResBean
2. 当拿到目标数据 data 时，因为可能还存在需要将 data 存到本地数据库的这类耗时操作，所以希望既包含主线程执行的 `onSuccess` 回调，也包含 IO 线程执行的 `onSuccessIO` 回调，让我们可以按需选取
3. 有足够详细的网络请求事件回调，例如：onStart、onSuccess、onSuccessIO、onCancelled、onFail、onFinally 等
4. 在网络请求失败时能自动向用户 Toast 提示失败原因。当然，也可以选择不 Toast 
5. 在发起网络请求时能够自动显示 Loading 加载框，在网络请求结束时（不管成功与否）都能自动隐藏 Loading。当然，也可以选择完全不显示 Loading。且这个过程要没有内存泄露的隐患
6. 希望网络请求框架在实现以上功能的同时，还能保持极低的引入成本，即不能对项目原有的 BaseView、BaseActivity 等具有强制的继承关系要求

以上对网络请求框架的要求，也都是 ReactiveHttp 所能提供的功能。下面就来详细介绍下如何接入 ReactiveHttp，内容可能有点多，但我也是希望能够做到尽量详细，请耐心看下去吧

这里为读者假设的前提就是：项目是已经应用 Google Jetpack 这套组件，并采用 `ViewModel + LiveData` 来搭建 MVVM 架构，且移动端和后端之间的数据交换格式是 Json

#### 四、IHttpResBean

现在，移动端和后端之间的数据交换格式大部分是 Json 文本。一般情况下，后端返回的数据格式类似如下所示，用整数 `status` 来标明本次请求是否成功，在失败时则直接 `showToast(msg)`，`data` 则需要移动端用泛型来声明了，最终我们往往就是会声明一个泛型类，类似于 `HttpResBean` 这样

```kotlin
{
    "status":200,
    "msg":"success",
    "data":""
}

data class HttpResBean<T>(val status: Int, val msg: String, val data: T)
```

ReactiveHttp 不知道外部最终会使用什么字段名来标识这三个值，所以需要外部继承于 `IHttpResBean` 来标明接口请求到的数据是否请求成功以及返回目标 data。例如，你可以这样来实现：

```kotlin
data class HttpResBean<T>(val status: Int, val msg: String, val data: T) : IHttpResBean<T> {

    override val httpCode: Int
        get() = status

    override val httpMsg: String
        get() = msg

    override val httpData: T
        get() = data

    override val httpIsSuccess: Boolean
        get() = status == 200

}
```

> 在我看来，ReactiveHttp 对于使用者的最大限制，就是已经预先假设了使用者的项目中后端返回的 Json 数据就一定是类似于 HttpResBean。虽然 HttpResBean 这类数据格式是目前的主流，但肯定也存在其它不同的格式类型，此时使用 ReactiveHttp 就不太合适了

#### 五、ApiService

在 interface 中声明 Api 接口，这也是 Retrofit 的通常做法。此时需要记得用 `suspend`修饰接口方法， `suspend` 是一个关键字，是 kotlin 协程引入的，当用该关键字修饰了接口方法时，Retrofit 内部就会采用协程的方式来完成网络请求

```kotlin
interface ApiService {

    @GET("config/district")
    suspend fun getProvince(): HttpResBean<List<DistrictBean>>

}
```

#### 六、BaseRemoteDataSource 

Google 曾经给出过一份开发指南，是建议将应用的数据来源（网络请求或者本地数据库读取等）都给隐藏在 DataSource 这个概念下，外部无需关心数据的来源，而只需要对 DataSource 透传出来的数据进行处理即可。ReactiveHttp 借鉴了这个思想，所以也提供了 `RemoteExtendDataSource` 交由外部来继承实现，RemoteExtendDataSource 包含了所有网络请求方法的定义，外部仅需要实现很少的字段和方法即可，而 ReactiveHttp 一共提供了三个 DataSource

1. BaseRemoteDataSource 。是所有 DataSource 最顶层的父类，开放了多个配置属性交由外部根据实际项目要求来进行自定义，外部不应该直接对其进行继承
2. RemoteDataSource 。继承于 BaseRemoteDataSource ，提供了**单个接口**进行请求的方法入口，如果外部不需要多个接口同时进行并发请求的功能，则可以继承于它
3. RemoteExtendDataSource。继承于 RemoteDataSource ，多扩展了**两个/三个接口**同时**并发请求**并统一回调的方法，外部可以继承于它

默认情况下，`BaseRemoteDataSource` 已经实现了大部分的构建逻辑，但大多数情况下使用者是需要进行一些自定义配置的，例如：自定义配置 OkHttpClient 和 Retrofit、当接口请求失败时上报 Exception、对异常信息进行格式化处理、中转控制回调流程等

外部需要先自己继承于 RemoteDataSource ，从而得到 `LocalRemoteDataSource` 作为自己项目中所有 DataSource 的直接父类。在默认情况下仅需要实现 `releaseUrl` 字段以及实现 `showToast` 方法即可。如果想要自定义 Retrofit ，注意是否需要保证 `OkHttpClient` 对象是否唯一，因为 `OkHttpClient` 是比较耗费系统资源的对象。其它自定义配置查看父类的注释即可

```kotlin
open class LocalRemoteDataSource<T : Any>(iActionEvent: IUIActionEvent?, serviceApiClass: Class<T>) : RemoteExtendDataSource<T>(iActionEvent, serviceApiClass) {

    companion object {

        private val httpClient: OkHttpClient by lazy {
            createHttpClient()
        }

        private fun createHttpClient(): OkHttpClient {
            val builder = OkHttpClient.Builder()
                    .readTimeout(1000L, TimeUnit.MILLISECONDS)
                    .writeTimeout(1000L, TimeUnit.MILLISECONDS)
                    .connectTimeout(1000L, TimeUnit.MILLISECONDS)
                    .retryOnConnectionFailure(true)
            val httpLoggingInterceptor = HttpLoggingInterceptor()
            httpLoggingInterceptor.level = HttpLoggingInterceptor.Level.BODY
            builder.addInterceptor(httpLoggingInterceptor)
            builder.addInterceptor(FilterInterceptor())
            return builder.build()
        }

    }

    /**
     * 实现此字段以便获取 release 环境下的接口 BaseUrl
     */
    override val releaseUrl: String
        get() = HttpConfig.BASE_URL_MAP

    /**
     * 允许子类自己来实现创建 Retrofit 的逻辑
     * 外部无需缓存 Retrofit 实例，ReactiveHttp 内部已做好缓存处理
     * 但外部需要自己判断是否需要对 OKHttpClient 进行缓存
     * @param baseUrl
     */
    override fun createRetrofit(baseUrl: String): Retrofit {
        return Retrofit.Builder()
                .client(httpClient)
                .baseUrl(baseUrl)
                .addConverterFactory(GsonConverterFactory.create())
                .build()
    }

    override fun showToast(msg: String) {
        Toast.makeText(MainApplication.context, msg, Toast.LENGTH_SHORT).show()
    }

}
```

这样，项目中不同模块下的业务，可以实现专属于该模块下的 DataSource。例如，对于请求省市区信息的模块，可以实现一个 `MapDataSource`

LocalRemoteDataSource 实现了针对本项目的全局配置，而 MapDataSource 也可以针对此模块业务实现自己的特定配置。此外，`executeLoading` 方法表示需要在网络请求时显示 Loading，`execute`方法则表示不需要

```kotlin
class MapDataSource(actionEventEvent: IUIActionEvent) : LocalRemoteDataSource<ApiService>(actionEventEvent, ApiService::class.java) {

    fun getProvince(callback: RequestCallback<List<DistrictBean>>) {
        executeLoading(callback) {
            getService().getProvince()
        }
    }

    fun getCity(keywords: String, callback: RequestCallback<List<DistrictBean>>) {
        executeLoading(callback) {
            getService().getCity(keywords)
        }
    }

    fun getCounty(keywords: String, callback: RequestCallback<List<DistrictBean>>) {
        executeLoading(callback) {
            getService().getCounty(keywords)
        }
    }

}
```

#### 七、BaseReactiveViewModel

上述一节内容指定了我们项目中的数据来源是 DataSource，那么我们发起网络请求的地方也就是在 ViewModel 里了，由于网络请求过程中需要完成一些自定义的 UI 层行为（显示 Loading 等），那么就需要 View 层和 ViewModel 之间有一个通信桥梁，即 LiveData。通过让 View 层来监听 LiveData 的数据变化，从而通知 View 层来完成指定的事情

ReactiveHttp 提供了一个默认的父类 ViewModel，即 `BaseReactiveViewModel` 交由外部来继承并作为项目中所有的父类 ViewModel

`BaseReactiveViewModel` 所需要实现的也仅是两个字段，如果外部不想直接继承于 `BaseReactiveViewModel`，那也可以自己来实现 `IViewModelActionEvent` 接口

```kotlin
open class BaseReactiveViewModel : ViewModel(), IViewModelActionEvent {

    override val lifecycleSupportedScope: CoroutineScope
        get() = viewModelScope

    override val vmActionEvent = MutableLiveData<BaseActionEvent>()

}
```

这样，就可以在 MapViewModel 发起网络请求了，并通过 Callback 拿到各个网络请求事件的回调通知

```kotlin
class MapViewModel : BaseReactiveViewModel() {

    private val mapDataSource = MapDataSource(this)

    val provinceLiveData = MutableLiveData<List<DistrictBean>>()

    fun getProvince() {
        mapDataSource.getProvince(object : RequestCallback<List<DistrictBean>> {

            override fun onStart() {

            }

            override fun onSuccess(data: List<DistrictBean>) {
                provinceLiveData.value = data[0].districts
            }

            override suspend fun onSuccessIO(data: List<DistrictBean>) {

            }

            override fun onCancelled() {

            }

            override fun onFail(exception: BaseException) {

            }

            override fun onFinally() {

            }

        })
    }

}
```

#### 八、BaseReactiveActivity

上面说了，网络请求过程中需要完成一些自定义的 UI 层行为（显示 Loading 等），那么就需要在 ViewModel 和 UI层 之间自动完成**通信桥梁**的绑定，这个绑定过程是通过 `BaseReactiveActivity` 的特定方法来实现的

BaseReactiveActivity 需要实现的主要方法有：

1. showLoading
2. dismissLoading
3. showToast

虽然 ReactiveHttp 默认提供了 BaseReactiveActivity 作为项目的最终**父类Activity**，但也支持外部通过自主实现 `IUIActionEventObserver` 来实现相同的功能，两者在使用上完全等价。而且外部来自主实现 `IUIActionEventObserver`也能够来定义 Loading 加载框的 UI，这在项目中通常都是必须的

外部通过  `by getViewModel(Class)` 方法来构建 ViewModel 对象并同时完成通信桥梁的绑定

```kotlin
class MapActivity : BaseReactiveActivity() {

    private val mapViewModel by getViewModel(MapViewModel::class.java) {
        stateLiveData.observe(it, Observer {
            when (it) {
                MapViewModel.TYPE_PROVINCE -> {
                    tv_topBarTitle.text = "省份"
                }
                MapViewModel.TYPE_CITY -> {
                    tv_topBarTitle.text = "城市"
                }
                MapViewModel.TYPE_COUNTY -> {
                    tv_topBarTitle.text = "区县"
                }
            }
        })
    }

}
```

#### 九、BaseRequestCallback

大多数情况下，接口请求时使用的 Callback 是 `RequestCallback`，其包含了所有的事件回调函数，外部可以根据需要来重写相应方法

需要注意的有点：

1. RequestCallback 会在接口请求失败时自动 Toast 失败原因，如果你想主动 Toast，则可以改用 RequestQuietCallback 
2. onSuccessIO 方法会在子线程进行调用，其具体意义看注释即可
3. **两三/三个** 接口同时并发请求时所用的 Callback 类型看：`SingleRequestCallback.kt` 和 `TogetherRequestCallback.kt` 两个文件，方法注释也都写得很清楚

```kotlin
/**
 * 使用以下回调，在请求失败时会自动 Toast 失败原因
 */
interface RequestCallback<T> : BaseRequestCallback {

    /**
     * 当网络请求成功时会调用此方法，随后会先后调用 onSuccessIO、onFinally 方法
     * @param data
     */
    @MainThread
    fun onSuccess(data: T) {

    }

    /**
     * 在 onSuccess 方法之后，onFinally 方法之前执行
     * 考虑到网络请求成功后有需要将数据保存到数据库之类的耗时需求，所以提供了此方法用于在 IO 线程进行执行
     * 注意外部不要在此处另开子线程，此方法会等到耗时任务完成后再执行 onFinally 方法
     * @param data
     */
    suspend fun onSuccessIO(data: T) {

    }

}

/**
 * 使用以下回调，在请求失败时不会 Toast 失败原因
 */
interface RequestQuietCallback<T> : RequestCallback<T>, QuietCallback
```

#### 十、BaseException

`BaseException` 是 ReactiveHttp 对请求过程中发生的各类异常情况的包装类，任何透传到外部的异常信息均会被封装为 BaseException 类型。ReactiveHttp 默认实现了其两个子类，分别用于表示两种异常情况：

1. ServerCodeNoSuccessException。服务器请求成功了，但 code != successCode
2. LocalBadException。请求过程抛出异常。可能是由于序列化导致的失败，或者是 HttpCode 非 200 等

```kotlin
/**
 * @param errorCode         服务器返回的错误码 或者是 HttpConfig 中定义的本地错误码
 * @param errorMessage      服务器返回的异常信息 或者是 请求过程中抛出的信息，是最原始的异常信息
 * @param localException    用于当 code 是本地错误码时，存储真实的运行时异常
 */
open class BaseException(val errorCode: Int, val errorMessage: String, val localException: Throwable?) : Exception(errorMessage) {

    /**
     * 是否是由于服务器返回的 code != successCode 导致的异常
     */
    val isServerCodeNoSuccess: Boolean
        get() = this is ServerCodeNoSuccessException

    /**
     * 是否是由于网络请求过程中抛出的异常（例如：服务器返回的 Json 解析失败）
     */
    val isLocalException: Boolean
        get() = this is LocalBadException

}

/**
 * 服务器请求成功了，但 code != successCode
 * @param errorCode
 * @param errorMessage
 */
class ServerCodeNoSuccessException(errorCode: Int, errorMessage: String) : BaseException(errorCode, errorMessage, null)

/**
 * 请求过程抛出异常
 * @param errorMessage
 * @param localException
 */
class LocalBadException(errorMessage: String, localException: Throwable) : BaseException(HttpConfig.CODE_ERROR_LOCAL_UNKNOWN, errorMessage, localException)
```

当接口请求失败时，外部可以通过 `BaseRequestCallback` 接口中的 `onFail(exception: BaseException)` 方法拿到 `BaseException` 对象，然后通过该对象来感知到是由于什么原因导致的失败

此外，你也可以自定义 BaseException 的子类，通过重写 `RemoteExtendDataSource` 的 `generateBaseException` 方法，来控制 `onFail` 方法接收到的异常类型

#### 十一、结尾

大部分重点以上内容已经阐述完毕，但由于个人文笔以及表达能力问题，有些读者可能还是会看得云里雾里，建议还是将代码 clone 下来实际体验下。ReactiveHttp 的示例代码也包含了一个完整的天气预报功能，通过示例代码可以帮助你更快入门

**感谢阅读**

 

