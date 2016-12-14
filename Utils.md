# 通用工具
  定义常用通用工具

  方法名 | 参数 | 返回值 | 说明
  ---- | ---- | ---- | ----
  each | obj {Object} - 目标对象<br> fn {Function} - 处理器 | -/- | 对象属性遍历, 数组元素遍历
  eachValue | obj {Object} - 目标对象<br> fn {Function} - 处理器 | -/- | 对象值属性遍历, 数组元素遍历
  eachFn | obj {Object} - 目标对象<br> fn {Function} - 处理器 | -/- | 对象函数属性遍历
  dateFormat | date {Date} - 日期<br> format {String} - 格式化规则(yMdhms) | {String} - 格式化日期字符串 | 日期格式化
  dateParse | dateStr {String} - 日期格式化字符串<br> pattern {String} - 格式化规则 | {Date} - 日期对象 | 解析日期字符串
  getRealUrl | url {String} - 相对路径<br>appendProject {Boolean} - true需要追加项目名称 | {String} - 完整URL | 获取真实URL
  getBaseUrl | appendProject {Boolean} - true需要追加项目名称 | 项目根访问路径 | 获取根路径
  copyProperties | dest {Object} - 接受对象<br>src {Object} - 来源对象<br>fn {Function} - 拷贝前置处理器 | -/- | 属性拷贝
  uniqueDelegate | ctxt {jQuery} - 被委托对象<br>selector {String} - 选择器<br>events {String} - 事件名, 多个事件使用空格分割  <br>fn {Function} - 事件处理器 | {jQuery} - 被委托对象 | 注册jQuery唯一委托事件
  queryParams | -/- | URL查询参数对象 | 获取查询参数
  queue | fn {Function} - 执行函数<br>time {Number} - 超时时长<br> loop {Boolean} - true:setInterval,false-setTimeout | 列队执行