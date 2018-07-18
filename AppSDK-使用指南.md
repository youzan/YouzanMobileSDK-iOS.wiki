## 开始使用

### 一、简述

使用有赞 H5版 SDK 可以将有赞整个电商交易的页面嵌入到开发者自身 App 内，可实现静默登录，跳转支付等功能，形成交易闭环。

`H5版SDK`基于 WebView 将有赞提供的 Html5 页面嵌入到 App 中。

### 二、快速体验

开发者通过 demo 来快速了解 SDK 的使用, 点击[下载demo](https://github.com/youzan/YouzanMobileSDK-iOS).

### 三、运行环境

• iOS 8.0 或更高.  
• Xcode 9.0 或更高版本（建议使用最新版本）

### 四、接入

详细的接入指南请查看:

* [5.x版本接入指南](https://github.com/youzan/YouzanMobileSDK-iOS/wiki/接入指南5.x)
* [6.x版本接入指南](https://github.com/youzan/YouzanMobileSDK-iOS/wiki/接入指南6.x)

### 五、使用

有赞`H5版SDK`依托于`YZWebView`来进行页面展示. 类似 UIWebView, 传入商城页面地址，就可以进行完整的商品展示购买流程。具体可参考DEMO。

#### 初始化 SDK

使用 SDK 前需要先初始化。

```objc
    // 生成一个配置对象
    YZConfig *conf = [[YZConfig alloc] initWithClientId:CLIENT_ID];
    conf.enableLog = NO; // 关闭 sdk 的 log 输出
    conf.scheme = SCHEME; // 配置 scheme 以便微信支付完成后跳转
    [YZSDK.shared initializeSDKWithConfig:conf]; // 使用配置初始化 SDK
```

#### 界面展示

使用 YZWebView 来展示商城界面

```objc
    ...
    ... // 初始化 YZWebView，纯代码或者Storybuard
    self.webView.noticeDelegate = self; // 实现代理方法，监听有赞相关的通知

    // 加载链接
    [self.webView loadRequest:urlRequest];
```

#### 登录态同步

当遇到需要登陆才可以访问的页面时，会触发下面的回调，此时去获取登录态信息，并同步给 SDK。

```objc
#pragma mark - YZWebViewNoticeDelegate

- (void)webView:(YZWebView *)webView didReceiveNotice:(YZNotice *)notice
{

    switch (notice.type) {
        case YZNoticeTypeLogin: // 收到登陆请求
        {
            // 这里应该调用登陆接口，获取到 access_token, cookie_key, cookie_value,
            // 并通过 -synchronizeAccessToken:cookieKey:cookieValue: 同步至SDK
            break;
        }
        case YZNoticeTypeShare: // 收到分享的回调数据
        {
            // 在这里自定义分享操作
            break;
        }
        case YZNoticeTypeReady: // Web页面已准备好，可以调用分享接口
        {
            // 这里可以启用分享按钮（如果有的话）
            break;
        }
        default:
            break;
    }
}
```

#### 认证

出于更好的安全性考虑, SDK从4.0版本开始调整了用户认证方式, 并且4.0以下版本SDK使用的用户认证方式将不再做支持.

新的认证方案如下图所示:

![认证方案示例图](https://img.yzcdn.cn/public_files/2017/03/03/83e0fb6c0104d6836bdbb662bf82338a.png)

其中从有赞服务端返回认证信息是一个包含用户登录态信息的JSON, 是完成APP内登录态认证的必要条件.

三方服务端获取认证信息可以参考[服务端登录态API调用](https://www.youzanyun.com/docs/guide/3400/3466)

##### 同步认证信息

你可以在初始化 SDK 之后就立即获取认证信息，并同步给 SDK. 也可以选择收到代理回调后再获取认证信息。  
同步给 SDK 的方法如下：

```objc
- (void)synchronizeAccessToken:(NSString *)token
                     cookieKey:(nullable NSString *)key
                   cookieValue:(nullable NSString *)value;
```

有时 SDK 会主动向你请求 Token 信息，此时可以通过 [服务端登录态API调用](https://www.youzanyun.com/docs/guide/3400/3466) 中的 initToken 接口获取到 token，并返回给 SDK。

```objc
...
YZSDK.shared.delegate = self;
...


#pragma mark - YZSDKDelegate

- (void)yzsdk:(YZSDK *)sdk
needInitToken:(void (^)(NSString * _Nullable))callback
{
    // 调用有赞云的初始化Token接口并返回 token. 见：https://www.youzanyun.com/docs/guide/3400/3466
    [YouzanAPI initTokenWithCompletionBlock:^(NSDictionary *info) {
         callback(info[@"access_token"]);
    }];
}
```

##### 清除认证信息

在三方App内发生用户切换或用户退出的时, 为了避免出现客户信息混乱, 请务必执行如下代码登出有赞用户角色.

代码示例:

```objc
- (void)logout;
```

#### 页面分享

如需要获取页面的分享信息, 需要调用 `YZWebView` 的 `-share` 方法来触发分享事件：

```objc
- (void)share;
```

触发分享操作后， `YZWebView` 会异步调用 `webView:didReceiveNotice:` 代理方法，`YZNotice` 的 `response` 会包含分享需要的各种信息。具体可参考DEMO。

> 并不是有赞的所有可见页面都能触发分享. 没有回调则代表该页面不可分享。

#### 日志开关

SDK 提供了日志功能，默认日志为关闭状态. 开发者可以通过 `YZConfig` 中的设置打开日志开关.

```objc
@property (nonatomic, assign) BOOL enableLog; /**< 是否开启控制台日志输出，默认为NO。仅在 DEBUG 模式下有效*/
```

### 六、常见问题

[https://github.com/youzan/YouzanMobileSDK-iOS/wiki/FAQ](https://github.com/youzan/YouzanMobileSDK-iOS/wiki/FAQ)

### 七、API 文档

[http://cocoadocs.org/docsets/YZAppSDK](http://cocoadocs.org/docsets/YZAppSDK)

