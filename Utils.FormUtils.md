# 表单工具

  * 标准表单回填建议使用[Form](https://github.com/git8023/Javascript-plugins/wiki/Form), 当前工具用于非标准表单控件, 例如:
  
  ```html
  <div class='details'>
    <img class='user-pic' prop-name-src='userPic'>
    <div class='item'>
      <b>用户昵称:</b>
      <span prop-name-text='nickName'></span>
    </div>
    <div class='item'>
      <b>VIP等级:</b>
      <span prop-name-text='vipLv'></span>
    </div>
  </div>
  ```

  * 表单回填

  ```javascript
  var ctnr     = $('.details'),
      propName = "prop-name-text",
      data     = {
                   userPic  : 'upload/user/amouse/zscssjdyztp.png', 
                   nickName : 'SpringSmr',
                   vipLv    : '3'
                 }
  // 默认直接回填到指定控件标签体中
  FormUtils.setPropVal(ctnr, propName, data);

  // 也可以手动处理
  FormUtils.setPropVal(ctnr, 'prop-name-src', data, function(name, val){    
    this.src = Utils.getRealUrl(val, true);
    return false; // 如果还需要默认处理方式, 不用返回值
  });
  ```

  * 接口说明

  方法名 | 参数 | 返回值 | 说明 
  --- | --- | --- | ---
  setPropVal | ctnr {jQuery} - 表单容器<br>propName {String} - 属性名<br>data {Object} - 数据对象<br>prehandler {Function} - 前置处理函数 | {jQuery} - 表单容器 | 表单数据回填

  * 回调函数说明

  方法名 | 参数 | 返回值 | 说明
  --- | --- | --- | ---
  prehandler | name {String} - 页面控件指定属性值, 如:prop-name="nickName"<br>val {Object} - 数据值 | false-阻止默认行为 | 数据回填前置处理函数