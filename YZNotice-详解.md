# YZNotice

YZNotice 是 AppSDK 提供给商家的一种事件通知，用来告知特定事件的发生，并提供相关参数，以便商家针对特定事件进行二次开发。

## YZNotice 类型

目前所提供的类型如下：

### YZNoticeTypeLogin
 登录通知

response
```

```

### YZNoticeTypeShare, // 接收到分享请求的结果回调
### YZNoticeTypeReady, // Web页面已准备好，分享接口可用。

### YZNoticeTypeAddToCart
 // 添加购物车
```
{
    alias = 3ewlegud0qcjp;
    "goods_cover" = "https://img.yzcdn.cn/upload_files/2018/05/22/FrDnpHsNrKRZZL8PtVdWt6WHs0d-.png?imageView2/2/w/100/h/100/q/75/format/png";
    "item_id" = 418975152;
    num = 1;
    "pay_price" = 1;
    "sku_id" = 36200306;
    title = "AppSDK\U6d4b\U8bd5-\U52ff\U52a8\U52ff\U5220";
}
```

### YZNoticeTypeBuyNow
// 立即购买
```
{
    alias = 3ewlegud0qcjp;
    "goods_cover" = "https://img.yzcdn.cn/upload_files/2018/05/22/FrDnpHsNrKRZZL8PtVdWt6WHs0d-.png?imageView2/2/w/100/h/100/q/75/format/png";
    "item_id" = 418975152;
    num = 1;
    "pay_price" = 1;
    "sku_id" = 36200306;
    title = "AppSDK\U6d4b\U8bd5-\U52ff\U52a8\U52ff\U5220";
}
```

### YZNoticeTypeAddUp
     // 点击结算时回调
```
{
    goodsList = "[{\"item_id\":424118372,\"sku_id\":36228450,\"alias\":\"2fmnp7iepzo6t\",\"title\":\"\U9752\U67e0\U6d4b\U8bd5\",\"num\":1,\"pay_price\":30,\"selected\":true},{\"item_id\":421736048,\"sku_id\":36197022,\"alias\":\"2xlbwimcwfr39\",\"title\":\"\U3010\U53f2\U4e0a\U6700\U5f3a\U706d\U87d1\U795e\U5668\U3011\U65e5\U672c \U5b89\U901f\U5c0f\U9ed1\U5e3d\U73af\U4fdd\U65e0\U6bd2\U706d\U87d1\U8782\U836f12\U679a \U5bb6\U7528\U5f3a\U6548\U706d\U87d1\U8782\U73af\U4fdd\U65e0\U6bd2\U65e0\U5473\",\"num\":1,\"pay_price\":14800,\"selected\":true},{\"item_id\":418975152,\"sku_id\":36200306,\"alias\":\"3ewlegud0qcjp\",\"title\":\"AppSDK\U6d4b\U8bd5-\U52ff\U52a8\U52ff\U5220\",\"num\":2,\"pay_price\":1,\"selected\":true}]";
}
```
### YZNoticeTypePaymentFinished 
// 付款完成时，回调
```
{
    "pay_type" = 0;
    status = 1;
    tid = E20180712171142040900001;
}
```
### YZNoticeTypeOther = 0, // 其他通知，用户无需关心