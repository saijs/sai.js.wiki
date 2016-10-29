# 前端监控脚本

## Table of Contents

1. [简介](Introduction.md)
1. 数据采集
1. [数据通信规格(v1)](data-specification-v1.md)
1. [数据通信规格(v2)](data-specification-v2.md)
2. 日志处理
3. 数据展现
4. 监控报警
4. [其他](others.md)


## 参考

* https://getsentry.com/
* http://trackjs.com/
* https://airbrake.io/
* https://rollbar.com/
* http://newrelic.com/
* [Error Stack](http://www.errorstack.com/) - A Simple Way to Collect and Analyze Errors.
* [http://damnit.jupiterit.com/](http://damnit.jupiterit.com/)

## Browsers supporting window.onerror

* Chrome 13+
* Firefox 6.0+
* Internet Explorer 5.5+
* Opera 11.60+
* Safari 5.1+

# About Sai

* [Fujiwara no Sai](http://senseis.xmp.net/?FujiwaraNoSai)
* [Sai's sex](http://senseis.xmp.net/?SaisSex)
* [Fujiwara-no-sai](http://en.wikipedia.org/wiki/Fujiwara-no-Sai)

## Cross Origin Resource Sharing

* [`<script>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/script)
* [{errorception} blog: Catching Cross-Domain JS Errors](http://blog.errorception.com/2012/12/catching-cross-domain-js-errors.html)
* http://enable-cors.org/
  * https://github.com/monsur/enable-cors.org
  * [Nginx](http://enable-cors.org/server_nginx.html)

```html
<script crossorigin src="*.js></script>
```

```js
response.writeHead(200, {
  'Content-Type': 'application/javascript',
  'Access-Control-Allow-Origin': '*'
})
```

## 其他

- https://www.zhihu.com/question/29953354