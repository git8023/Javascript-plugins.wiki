# 表单插件

  通过最简单代码调用实现表单校验/数据获取/数据回填的功能

  * 在控件中配置

  ```html
  <input 
      type            = "text" 
      name            = "text"
      regexp          = "{Regexp}"
      regexp-error    = "{RegexpErrorMessage}"
      eq-to           = "{jQuerySelector}"
      eq-to-error     = "{equalToErrorMessage}"
      not-eq-to       = "{jQuerySelector}"
      not-eq-to-error = "{notEqualToErrorMessage}"
      remote-url      = "{RemoteUrl}"
    />
  ```

  * 配置说明

  属性名 | 属性值 | 说明
  ---- | ---- | ----
  regexp | {Regexp} | 正则表达式校验, 示例: regexp="/^.+$/"
  regexp-error | {String} | 正则表达式校验错误消息, 示例: regexp-error="当前值不能为空"
  eq-to | {String} | 相同值校验, 属性值为`jQuerySelector`, 示例: eq-to="[name='password']:first"
  eq-to-error | {String} | 相同值校验错误消息, 示例: not-eq-to="两次密码输入不一致"
  not-eq-to | {String} | 异同值校验, 属性值为`jQuerySelector`, 示例: not-eq-to="[name='account']:first"
  not-eq-to-error | {String} | 异同值校验错误消息, 示例: not-eq-to-error="密码不能与账户名相同"
  remote-url | {String} | 远程校验, 属性值为远程校验地址, 示例: remote-url="exists/account.do"

  * 快速入门

  ```javascript
  // formCtnr - form container, 表单容器, 不限于FORM控件可以是任意元素
  // debug    - 是否进入Debug模式, 在Debug模式中, 将在浏览器控制台打印一些有助于调试的信息
  var form = Form(formCtnr, debug);

  // refreshCache - 是否刷新已缓存的表单项, 推荐仅在表单项或name属性值发生变化时使用true
  var formData = form.getData(refreshCache);
  // 表单数据对象说明:
  // Key    - {String} 表单控件name属性值, name属性非法时将排除该值
  // Value  - {String|Array} 典型表单控件仅包含单个值, 当包含input[type=checkbox]或select[multiple]时, 值为数组类型

  // 表单校验依赖于正则表达式
  var validPass = form.validate({
                    validAll        : true,
                    validSuccess    : function(item, val){},
                    validFailed     : function(item, val){},
                    remoteHandler   : function(item, rData){},
                    validCompleted  : function(result){}
                  });
  ```

  * 表单校验`validate()`函数参数说明(值配置)

  参数名 | 类型 | 取值范围 | 说明
  --- | --- | --- | ---
  refreshCached | {Boolean} | true/false | 是否刷新表单项缓存
  validAll | {Boolean} | true/false | true-总是验证所有表单项,<br>false-遇到验证失败时停止验证.


  * 表单校验`validate()`函数参数说明(事件配置)

  事件名 | 参数 | 返回值 | 说明
  ---- | ---- | ---- | ----
  validSuccess | item-表单控件, value-值 | -/- | 验证通过回调函数
  validFailed | item-表单控件, value-值, errMsg-错误消息 | -/- | 验证失败回调函数
  remoteHandler | item-表单控件, resultData-服务器响应数据 | -/- | 远程验证回调函数
  validCompleted | validResult-校验结果,validate()返回值与当前结果一致 | -/- | 验证完成后回调函数

  * 方法说明

  方法名 | 参数 | 返回值 | 说明
  ---- | ---- | ---- | ----
  registerEvents | 参照 :表单校验事件配 | {this} | 事件注册
  getData | refreshCached{Boolean}-刷新表单项缓存 | {this} | 表单对象
  validate | validConf | {Boolean}-true:通过, false-失败 | 表单校验
  recover | -/- | -/- | 清空表单项, 恢复至初始状态
  backfill | formData{Object}-表单数据<br>beforeHandler{Function}-填充表单项统一前置处理器<br><br>namedHandlers{Object}-填充表单项指定名称处理器, 优先级高于beforeHandle<br>Key : {String} 表单项名称<br>Value : {Function} 处理器. 参数 : {item, value}; <br>返回值:false-终止当前表单回填 | -/- | 表单数据回填
