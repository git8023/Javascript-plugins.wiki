# 可滑动/缩放横幅
  通过对`IScroll-zoom(v5.1.3)`增强, 能编写更少的代码实现可滑动/缩放的横幅效果. 推荐用作[Banner](https://github.com/git8023/Javascript-plugins/wiki/Banner)查看详情使用

  * 依赖

    * iscroll-zoom.js `v5.1.3`

  * 如何使用

    ```javascript
    // 获取实例
    var banner = IScrollBanner.instance;
    // 或通过多实例方式获取
    // var banner = IScrollBanner();
    
    // 注册事件
    banner.registerEvents({
      beforeAppend  : function(item, index){
        // 过滤当前项
        // return false;
      },
      afterAppend   : function(item, index){
        // 返回false, 禁止当前项缩放
        // return false;
      }
    });
    
    // 初始化
    var imgSrcArr = ["1.png","2.png"];
    banner.init(imgSrcArr);
    ```

  * 方法说明
  
  方法名 | 参数 | 返回值 | 说明
  --- | --- | --- | ---
  registerEvents | 参考事件说明 | {IScrollBanner} | 事件注册
  init | srcArr{Array} - 图片路径 | {IScrollBanner} | 初始化
  initByContainer | $ctnr{jQuery} - 图片容器<br>filter{Function} - 过滤器 | {IScrollBanner} | 通过控件初始化, 会查询容器中所有图片控件
  destroy | -/- | -/- | 释放资源

  * 事件说明
  
  事件名 | 参数 | 返回值 | 说明
   --- | --- | --- | --- 
   beforeAppend | item{jQuery} - 图片容器<br>index{Number} - 当前图片索引 | false - 过滤当前图片 | 图片项追加到容器之前
   afterAppend |  item{jQuery} - 图片容器<br>index{Number} - 当前图片索引 | false - 当前图片禁用缩放功能 | 图片追加到容器后
   