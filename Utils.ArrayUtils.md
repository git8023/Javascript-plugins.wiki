# 数组工具集

  数据对象的扩展工具集

  * 接口说明

  方法名 | 参数 | 返回值 | 说明
  --- | --- | --- | ---
  group | arr {Array} - 对象数组<br>keyName {String} - 指定每个元素的属性名,作为Map的Key | {Object} - 使用KeyName作为Key的映射集合, 相同Key将使用数组保存 | 数组元素分组
  limit | arr {Array} - 对象数组<br>length {Number} - 分段长度,默认不分段处理<br>limitHandler {Function} - 分段数据处理器 | -/- | 数组分段处理

  * 接口处理器说明

  方法名 | 参数 | 返回值 | 说明
  --- | --- | --- | ---
  limitHandler | counter {Number} - 分段计数器<br> this {Array} - 当前分段子数组 | false - 阻止后续处理 | 数组分段处理器

