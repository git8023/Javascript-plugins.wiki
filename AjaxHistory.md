# 异步加载管理

  用于ajax加载的页面支持浏览器前进/后退功能, 详情查看[示例代码](https://github.com/git8023/Javascript-plugins/tree/master/src/common-utils/ajaxHistoryUtil), 当前工具在 Utils.js 中定义

  ```javascript
  // 注册需要监控的hash值
  // hash     - 需要监控的hash值
  // handler  - 处理程序
  // coverage - 
  AjaxHistoryUtils.instance.registerHandler(hash, function(curr, pre){

    // 在浏览器地址栏hash值发生变化时, 
    // 如果与指定的 href相同, 
    // 就会执行当前函数
    $("#ctt").load(curr);
  }, coverage, context);

  // 注销指定hash监控
  AjaxHistoryUtils.instance.unregister(hash);
  ```