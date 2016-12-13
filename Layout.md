# 布局
  布局控件包括[上下布局](#上下布局)/[左右布局](#左右布局), 可以嵌套使用

## 上下布局 
  * 首先引入必要文件  
    * jQuery   : 1.10+  
    * util     : Utils.js(本项目)  
    * UDLayout : UDLayout.js(本项目)   
 
  * HTML配置
  
  ```html
  <div class="container">
    <div class="layout-ud-container">
      <div class="layout-top"></div>
      <div class="layout-down"></div>
    </div>
  </div>
  ```
  * JS代码
  
  ```javascript
    $(function(){
        // 获取布局器
        var layout = new UDLayout($(".layout-ud-container"), true);
        // 注册事件, 必须在初始化之前执行
        layout.registerEvents({completed:function(){console.log(this);}});
        // 初始化布局器
        layout.init(0.3);
    });
  ```

## 左右布局  
  * 首先引入必要文件  
    * jQuery   : 1.10+  
    * util     : Utils.js(本项目)  
    * LRLayout : LRLayout.js(本项目)   
 
  * HTML配置
  ```html
  <div class="container">
    <div class="layout-ud-container">
      <div class="layout-left"></div>
      <div class="layout-right"></div>
    </div>
  </div>
  ```
  * JS代码
  
  ```javascript
    $(function(){
      // 获取布局器
      var layout = new LRLayout($(".layout-ud-container"), true);
      // 注册事件, 必须在初始化之前执行
      layout.registerEvents({completed:function(){console.log(this);}});
      // 初始化布局器
      layout.init(0.3);
    });
  ```