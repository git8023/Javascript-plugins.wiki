# Banner

  轮播横幅, 可用户广告展示, 商品详情等图片展示

## 快速使用

  * 在HTML控件中定义插件相关属性

 ```html
  <div style="width:50%; margin:10px auto; border:1px solid #F00"> 
    <div class="slider-container2" 
        style="border:2px solid #DDD; border-radius:5px;" 
        slider-speed="1000" slider-pause="2500" 
        slider-scroll-offset="0" slider-offset-speed="0"> 
        <div >
          <ul class=""> 
              <li><img src="img/1.jpg"/></li> 
              <li><img src="img/2.jpg"/></li>     
              <li><img src="img/3.jpg"/></li>     
              <li><img src="img/4.jpg"/></li>     
          </ul>     
        </div>     
    </div>     
  </div>     
 ```     
  * 通过`$.slider()`激活控件

 ```javascript
  $(function(){
    $(".slider-container2").slider();
  });
 ```

  * 配置说明

 属性名 | 属性值 | 说明
 ------ | ----- | -----
 slider-speed | {Number}正整数 | 项切换时间  
 slider-pause | {Number}正整数 | 项停留时间  
 slider-scroll-offset | {Number}正整数 |  项切换时偏移量  
 slider-offset-speed | {Number}正整数 | 偏移量执行时间  

## 通过对象方式使用

  * 在HTML控件中定义插件相关属性

 ```html
<div style="width:50%; margin:10px auto; border:1px solid #F00">
  <div class="slider-container" style="border:2px solid #DDD; border-radius:5px;">
      <div >
        <ul>
            <li><img src="img/1.jpg"/></li>
            <li><img src="img/2.jpg"/></li>
            <li><img src="img/3.jpg"/></li>
            <li><img src="img/4.jpg"/></li>
        </ul>
      </div>
  </div>
</div>
 ```

  * 使用`Banner`对象激活

  ```javascript
  $(function() {
        // 获取容器
    var el            = $(".slider-container"),
        // 获取Banner对象
        slider        = new Banner(el, true);
        // Banner事件构建器
        eventBuilder  = new BannerEventBuilder(),
    eventBuilder
      .completed(function(){
        console.log("completed");
      }).play(function(){
        console.log("play:");
      }).swapping(function($curr, $next){
        console.log("swapping:");
      }).swapped(function($curr){
        console.log("swapped:");
      });

  slider

    // 注册事件
    .registerEvents(eventBuilder)

    // 初始化
    .init()

    // 开始切换
    .play();
  });
  ```

  * 事件说明

 事件名 |  参数 | 返回值 | 说明
 ------| ---- | ---- | ----
 completed | -/- |  -/- | 初始化完成后
 swapping | $current {jQuery} - 当前展示的项<br/>$next {jQuery} - 下一个要展示的项 | false - 停留在当前项 | 项切换前
 swapped | $current {jQuery} - 当前展示的项 | -/- | 项切换完成后
 pause | $current {jQuery} - 当前展示的项 | -/- | 鼠标悬停暂停时
 play | -/- | -/- | 鼠标离开后