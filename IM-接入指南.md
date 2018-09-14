IM消息通知相关功能正在公测中，公测期间免费，如有需求，可联系微信：youzanmin

在新版本中我们提供了消息长连接方案，解决了以往客户退出聊天咨询 H5 页面后无法及时收到消息问题。效果如下：

![](http://7xt7s8.com2.z0.glb.clouddn.com/IM.gif)

实现上述效果只需四步步操作：

* 开启长连接功能
* 实现长连接代理
* 跳转聊天咨询 H5 页面
* 展示未读数

## 开启长连接功能

在初始化 APP SDK 时，设置 `enableSocket ` 属性为 YES，则开启了长连接功能；NO 为关闭。

```objective-c
YZConfig *config = [YZConfig new];
config.enableSocket = YES;
```

## 实现长连接代理

SDK 内部已经实现长连接的连接和重连处理，App 只需要实现 `socketDelegate ` ，处理长连接的连接状态和消息即可。

```objective-c
// 建议在初始化 SDK 时就赋值 delegate。
YZSDK.shared.socketDelegate = self;
```

 YZSocketDelegate 提供了长连接成功，异常和失败接口。App 可以根据需要实现提示处理。

```objective-c
/**
 *  连接已建立
 */
- (void)socketDidConnect {
    [self showLog:@"socket 已连接"];
}

/**
 *  建立连接时检测到 token 失效
 */
- (void)connectionAuthAppraisalFailedWithErorr:(NSError *)error {
    [self showLog:[NSString stringWithFormat:@"socket token error: %@", error.localizedDescription]];
}

/**
 *  重连失败或者无网络导致失去连接
 */
- (void)lostConnection {
    [self showLog:@"socket 连接已断开"];
}
```

并且在 YZSDK.h 中提供了 `connectState ` 属性，用于获取当前的连接状态。

```objective-c
NSInteger state = YZSDK.shared.connectState;
```

长连接连接成功后，当 App 未在聊天咨询 H5 页面时，从服务端接收到的消息会通过该接口，App 可对消息进行提示，引导用户点击查看。

```objective-c
/**
 *  接收到消息
 */
- (void)socketReceivedMessage:(YZMessageModel *)message {
    // 提示从服务端收到的消息
    UIAlertController *alert = [UIAlertController alertControllerWithTitle:@"接收到消息" message:message.content preferredStyle:(UIAlertControllerStyleAlert)];
    UIAlertAction *ignore = [UIAlertAction actionWithTitle:@"忽略" style:(UIAlertActionStyleCancel) handler:nil];
    UIAlertAction *check = [UIAlertAction actionWithTitle:@"前往查看" style:(UIAlertActionStyleDefault) handler:^(UIAlertAction * _Nonnull action) {
        // 跳转到聊天咨询 H5 页面
        YZIMWebViewController *imVC = [[YZIMWebViewController alloc] initWithKdtID:kdtID];
        [self.navigationController pushViewController:imVC animated:YES];
    }];
    [alert addAction:ignore];
    [alert addAction:check];
    [self.navigationController presentViewController:alert animated:YES completion:nil];
}
```

## 跳转聊天咨询 H5 页面

当 App 在前台收到长连接推送的消息或在后台收到 APNs 推送的消息时，可以通过 `YZIMWebViewController` ，跳转到聊天咨询 H5 页面。

在打开聊天咨询 H5 页面时会检查 App 的登录态，务必在 `loginHanlder` 中处理登录操作才可正常使用。当用户取消登录或者登录失败时可在 `loginFailedHanlder` 做失败处理。 

```objective-c
YZIMWebViewController *imVC = [[YZIMWebViewController alloc] initWithKdtID:kdtID];
imVC.loginHanlder = ^{
	// 处理登录流程
};
imVC.loginFailedHanlder = ^{
    // 处理失败提示
	[YZSHUD showMessage:@"请先登录~"];
};
[self.navigationController pushViewController:imVC animated:YES];
```

## 未读数获取

在 YZSDK.h 中也提供了未读消息的获取，可用于展示未读数红点。

```objective-c
/**
 获取消息未读数

 @param callback 返回未读数
 */
[YZSDK.shared getMessageUnreadNumber:^(NSError * _Nonnull error, NSUInteger number) {
    if (error) {
        [self showLog:error.localizedDescription];
    } else {
        [self showLog:[NSString stringWithFormat:@"消息未读数为: %lu", (unsigned long)number]];
    }
}];
```

