# 滑动加载包装器

  简单封装`IScroll-probe`,将滑动API具体化. 实现上拉/下拉功能.

  * 准备HTML结构

  ```html  
  <div id="wrapper">
    <ul>
      <li id="down" class="clear"></li>
      <li>Item 001</li>
      <li>Item 002</li>
      <li>Item 003</li>
      <li>...</li>
      <li>Item 098</li>
      <li>Item 099</li>
      <li>Item 100</li>
      <li id="up" class="clear"></li>
    </ul>
  </div>
  ```

  * API使用

  ```javascript
      // 获取IScroll实例
      // probeType:3, 从v5开始需要指定改值才可监控scroll事件
  var iscroll = new IScroll("#wrapper",{probeType:3}),

      // 获取包装器实例
      wrapper = new IScrollWrapper(iscroll, 30);

  // 注册包装器事件
  wrapper.registerEvents({
      // direction{String}[down|up] 滑动超出边界外时 
      boundary  : function(direction){
        switch(direction) {
        case "up": 
          $("#up").html("松开加载更多数据"); break;
        case "down": 
          $("#down").html("松开刷新"); break;
        break;
        }
      }, 

      // direction{String}[down|up] 移动方向 -/- 移动时执行(包括边界内) 
      moving    : function(direction){ 
        switch(direction) {
        case "up": 
          $("#up").html("上拉加载更多数据"); break;
        case "down": 
          $("#down").html("下拉刷新"); break;
        case "stop": 
          $(".clear").html("");
        break;
        }
      },

      // 下拉事件, 至少需要前置触发boundary事件 
      slideDown : function(){
        $("<li/>",{html:++count}).insertAfter($("#down"));
        this.refresh();
      },

      // 上拉事件, 至少需要前置触发boundary事件 
      slideUp   : function(){
        $("<li/>",{html:++count}).insertBefore($("#up"));
        this.refresh();
      }
    });
  ```

  * 增强版事件

  事件名|参数|返回值|说明 
 ------| ---- | ---- | ----
  boundary | direction{String}[down/up] 移动方向 | -/- | 滑动超出边界(OffsetHeight指定值外)时
  moving | direction{String}[down/up/stop] 移动方向 | -/- | 滑动超出边界(OffsetHeight指定值内)时 
  slideDown | -/- | -/- | 下拉事件, 至少需要触发boundary事件  
  slideUp | -/- | -/- | 上拉事件, 至少需要触发boundary事件  

  * 事件执行顺序
  
    * moving(up|down) -> moving(down|up) -> moving(stop)
    * moving(up) -> boundard(up) -> moving(down) -> moving(stop) -> slideUp()
    * moving(down) -> boundard(down) -> moving(up) -> moving(stop) -> slideUp()
  
  * 小贴士
  
    如果初始内容没有超过视窗容器, 可设置内容容器最小高度[min-height:101%;]