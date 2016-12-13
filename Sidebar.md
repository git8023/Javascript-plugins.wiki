# 侧边栏
  每个侧边栏实例对象代表一个侧边栏, 如果要同时展示多个时, 需要获取多个`Sidebar`对象

  * 模块引入
    * jquery  
    * Utils.js(本项目) 
    * SideBar.js(本项目)



  * 通过javascript代码初始化侧边栏

  ```javascript
  // 获取侧边栏实例对象
  var sidebar = new Sidebar();
  // 通过配置数据初始化
  sidebar.init({
    direction : "right",              // {String} CSS Class样式,  默认值:up-Λ, right->, down-V, left-< 侧边栏所在的方向 
    closeIco  : "sidebar-back-ico",   // {String} up/right/button/left 关闭按钮图标样式 
    mainTitle : "Main Title",         // {String|jQuery|DOM} any 主标题 
    subTitle  : "Sub Title",          // {String|jQuery|DOM} any 副标题 
    width     : 0.6,                  // {Number} 0.1~1.0之间时使用百分比, 否则使用像素单位 容器占整个屏幕的宽度, 高度总是100% 
  });
  // 注册事件
  sidebar.registerEvents({
    opening : function(){console.log("opening");},  // false-阻止打开 侧边栏打开前 
    opened  : function(){console.log("opened");},   // 侧边栏打开后 
    closing : function(){console.log("closing");},  // false-阻止关闭 侧边栏关闭前 
    closed  : function(){console.log("closed");},   // 侧边栏关闭后 
  });
  // 显示侧边栏
  sidebar.show();
  // 隐藏侧边栏, 点击侧边栏外部区域或点击ICO区域
  sidebar.hide();
  ```
  
  * 配置说明  
  
  属性名 | 类型 | 范围 | 说明
 ------| ---- | ---- | ----
  direction | {String}  |  top/right/bottom/left | 侧边栏所在的方向
  closeIco  |  {String|jQuery} | -/- | 图标
  mainTitle  |  {String|jQuery} | -/- | 主标题
  subTitle | {String | jQuery} | -/- | 副标题
  width | {Number} | 0.1~1.0之间时使用百分比, 否则使用像素单位 | 左右侧边栏作为宽度, 上下侧边栏作为高度
  speed | {Number} | 正整数 | 动画执行时间
  
  * 可用方法 
  
  方法名 | 参数 | 返回值 | 说明
  -----|----|----|----
  init | 参考配置说明 |{Sidebar}| 初始化配置 |
  show | -/- |{Sidebar}|显示侧边栏
  sidebar | -/- |{Sidebar}|隐藏侧边栏
  registerEvents|参考事件说明|{Sidebar}|注册事件
  setIco|{String/jQuery} 图标|{jQuery} 图标容器控件|设置图标
  setMainTitle|{String/jQuery} 主标题|{jQuery} 主标题控件|设置主标题
  setSubTitle|{String/jQuery} 副标题|{jQuery} 副标题控件|设置副标题
  setBody|$body {String/jQuery} 主体内容<br>hasProject {String} 需要远程加载数据时, 需要指定URL中是否需要包含项目名(端口号后第一个文档结构)|{jQuery} 主体内容控件|设置主体内容,内容为字符串时解析为远程加载URL
  refresh|-/-|{Sidebar}|重置主体内容高度设置

  * 事件说明

  事件名|参数|返回值|说明
  ----|----|----|----
opening|-/-|{Boolean} false-阻止打开|侧边栏打开前 
opened|-/-|-/-|侧边栏打开后 
closing|-/-|{Boolean} false-阻止关闭|侧边栏关闭前 
closed|-/-|-/-|侧边栏关闭后 