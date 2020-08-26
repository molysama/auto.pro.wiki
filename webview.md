本模块封装了webview的功能，并提供了比较便捷的双向通信功能。
Auto.pro部分版本的`JavaAdapter`存在bug，无法正常使用`webview`，目前已知无法使用的版本: Auto.pro 7.0.4-1 ~ Auto.pro 8.0.2。

## 安装模块
```bash 
npm i "@auto.pro/webview" -S
```

## 启用插件并加载网页
```javascript
import core, { use } from "@auto.pro/core"
import WebviewPlugin, { run } from "@auto.pro/webview"

core()

use(WebviewPlugin)

const htmlPath = 'http://www.baidu.com'
const wv = run(htmlPath)
```

## API说明
### run (url: string, option?: object)
- option.xmlString: string  
可自定义webview的容器xml，默认为一个占全屏的webview
- option.webviewId: string  
当自定义webview的xml时，需要指定`webviewId`，应与xml内webview的id一致，默认为`webview`  

run成功执行之后会得到一个对象，对象有以下方法和属性
### on(eventName: string, callback: Function): void
`on`可以监听到HTML发送的`prompt`事件，下面是一个示例
```javascript
//------------    html 部分    -------------
document.getElementById('btn').onclick = () => {
  var params = { x: 1, y: 2 }
  prompt('hello', JSON.stringify(params))
}

//---------------- auto 部分   --------------
const wv = run(htmlPath)
wv.on('hello', values => {
  console.log(values)
})

```
点击HTML的`btn`时，会发送一个`prompt`事件，此时将触发auto对`hello`的监听，并得到一个参数（params），如果`hello`的回调有返回值，则HTML会获取到该值。这就是HTML向auto通信的过程。
### off(eventName: string): void
取消对应`on`的监听
### runHtmlFunction(fnName: string, ...options): Promise<any>
此函数能使auto执行HTML的`fnName`方法，返回一个`Promise`对象。示例如下：
```javascript
wv.runHtmlFunction('console.log', 'helloworld').then(value => {
})
```
### runHtmlJS(jsString: string): Promise<any>
与`runHtmlFunction`相似，但是它可以执行任意JS语句，比如获取网页的标题:
```javascript
wv.runHtmlJS('document.title').then(value => {
  toastLog(value)
})
```
### webview: UIObject
指向对应`webviewId`的auto对象