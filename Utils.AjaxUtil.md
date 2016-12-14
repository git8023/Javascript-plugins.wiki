# 异步请求工具

  * 快速使用

  ```javascript
  // 获取全局统一实例
  var instance = AjaxUtil.instance;

  // 独立实例
  var instance = AjaxUtil();

  // 请求拦截
  instance.beforeSend = function(ajaxParam){}

  // 统一错误处理
  instance.errHandler = function(errData){}
  ```

  * 接口列表

  方法名 | 参数 | 返回值 | 说明
  --- | --- | --- | ---
  ajax |  参考 $.ajax | -/- | Ajax请求, 可接受任意指定响应值
  jsonAjax | 参考 $.ajax | -/- | Ajax请求, 仅接受`JSON`响应格式, 且请求类型为`POST`
  beforeSend | param {Object} - 请求数据 | false - 拦截请求 | 异步请求发送前
  errHandler | errData {Object} - 错误数据 | -/- | 统一错误处理方式, 参照 $.ajax 错误处理
  afterSend  | rData {Object} - 服务器响应数据 | false - 阻止success处理器 | 服务器响应后

