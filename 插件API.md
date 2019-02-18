### 须知：

1. `notificationClass`为[库实例化的变量](https://github.com/OBKoro1/notification-Koro1/wiki#1-%E5%AF%BC%E5%85%A5--%E5%88%9D%E5%A7%8B%E5%8C%96)
2. 插件对所有的参数都会进行验证，请按照规范调用API

### initNotification(userSelectFn)

* 参数

   * { Function }  userSelectFn 权限请求回调

* 用法:

通知权限验证与权限请求，结果传到`userSelectFn`的参数中，[根据参数不同执行不同操作](https://github.com/OBKoro1/notification-Koro1/wiki#4-%E8%AF%B7%E6%B1%82%E7%94%A8%E6%88%B7%E6%8E%88%E6%9D%83)。

```js
const userSelectFn = msg => {
  // 根据参数不同执行不同操作
}; 
notificationClass.initNotification(userSelectFn);
```
#### notificationEvent(callObj)

* 参数

    * { Object } callObj 要监听通知的事件都写在属性中，属性的value值必须为函数。

* 用法：

1. 要监听的通知事件都写在对象中。 
2. 该API应在`userAgreed`(推送通知)之前调用，否则事件将监听不到
3. API可以重复调用，再一次调用将覆盖上一个的回调，再次推送通知，就会使用新的回调。

```js
// 点击弹窗的回调
const eventObj = {
  // 点击通知回调
  onclick: e => {
    console.log("点击通知打开百度", e);
    window.open("https://www.baidu.com/", "_blank");
  },
  // 通知遇到错误回调
  onerror: e => {
    console.log("通知报错", e);
  }
  // 更多事件
};
notificationClass.notificationEvent(eventObj);
```

#### userAgreed()

* 参数：无
* 用法：

推送通知，前提是用户已经[授权](https://github.com/OBKoro1/notification-Koro1/wiki/%E6%8F%92%E4%BB%B6%E6%95%B0%E6%8D%AE#state)。

```js
notificationClass.userAgreed(); // 直接调用
```

### notificationTimeoutFn(timeout)

* 参数

  * {number} timeout 设置不自动关闭的通知在多少毫秒后自动关闭

* 用法

在食用之前，你应该了解一下[Notification参数](https://github.com/OBKoro1/notification-Koro1/wiki/%E5%8D%9A%E5%AE%A2-notification%E6%B5%8F%E8%A7%88%E5%99%A8%E6%A1%8C%E9%9D%A2%E9%80%9A%E7%9F%A5#notification%E7%9A%84%E5%8F%82%E6%95%B0)的requireInteraction选项：保持通知不自动关闭。

这个API运行之后，可以让那些设置了不自动关闭的通知，在timeout毫秒后自动关闭。

```js
if (this.notificationClass.support) { 
  // 在浏览器支持notification之后运行 这样可以对每个不自动关闭的通知 起作用
  notificationClass.notificationTimeoutFn(6000); // 设置不自动关闭的通知在6秒后自动关闭
}
```

ps:没有设置不自动关闭的通知，在chrome浏览器是在4.5秒后自动关闭，在safari浏览器下是5秒后自动关闭

### close()

* 参数：无
* 用法：

关闭当前(最后一个正常显示)的通知。

你应该起码在推送一个通知(`userAgreed`)之后调用该API，因为在未显示通知之前`notification`的值为null

```js
notificationClass.close() // 可以重复调用
```

### closeAll()

* 参数：无
* 用法：

关闭所有通知。

```js
notificationClass.closeAll()
```

### replaceTitle(title)

> 下面几个API是用来替换/更新配置的，不用每次都走一遍一大推配置。

* 参数: 

   * { string } title 要替换的通知标题

* 用法

替换`title`(通知的标题)

```js
notificationClass.replaceTitle('新标题')
```

### replaceOptions(options)

* 参数

  * {Objcet} options 要替换的通知配置

* 用法：

整体提换`options`（通知的配置）

```js
notificationClass.replaceOptions(options)
```

### updateOptions(config)

* 参数

   * {Object} config 对象中的属性为要替换的配置

* 用法

更新部分通知配置。

```js
notificationClass.updateOptions(config)
```