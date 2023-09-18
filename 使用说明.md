## 特性说明

### 按住 `alt` 键即可选中弹窗气泡中文字，松开鼠标即可复制

> V1.8新特性

macOS系统按住 `option` 键有相同效果

### 控制弹窗区域距离右边和上边的距离

> V1.8新特性

在引入 `script` 前进行对 `rPaddingTop` 和 `rPaddingRight` 进行定义，未定义时默认为20

### 弹窗消失方式

1. 点击弹窗使弹窗消失
* 在弹窗显示的时候点击弹窗气泡即可使得弹窗消失
2. 在发送弹窗时使弹窗定时消失
* 在js中发送弹窗时将其 `autoDisappearTime` 设置为非0正整数，即可实现对应数毫秒后自动关闭弹窗

### 弹窗出现方式

弹窗可在右上角出现，新弹窗可以设置在已有弹窗上面出现（设置 `position ` 为 `"up"`）或者已有弹窗下面出现（设置 `position ` 为 `"down"`）

默认为在上方出现

## 使用示例

### 使用方法1

```html
<script>
    // V1.8新特性：新增控制弹窗在靠近右边和上边时的距离
    var rPaddingTop = 10; // 距离顶部距离，默认20px
    var rPaddingRight = 10; // 距离右边距离，默认20px
</script>
<!-- 引入js文件 -->
<script src="https://randallanjie.com/js/notification.js"></script>
<script>
    // 再在script中调用 showMessage() 方法即可
    showMessage('我是消息～', 0, 'up', 0);
</script>
```

### 使用方法2

<del>鼠标右键点击选择查看网页源代码</del>

## 参数说明

> showMessage(msg, save, position, autoDisappearTime);

message 弹窗内容 支持 HTML 片段

save 是否保存到sessionStorage中，1 保存，0 不保存

position 在顶部显示还是在底部显示，up 顶部，down 底部

autoDisappearTime 自动消失时间，0 不消失，其他 固定ms消失

## 注意

`message` 属性虽然支持传入 `HTML` 片段，但是在网站上动态渲染任意 `HTML` 是非常危险的，因为容易导致 `XSS` 攻击。 因此请确保 `message` 的内容是可信的，永远不要将用户提交的内容赋值给 `message` 属性。由于本项目是js插件，用户能直接在控制台调用 `showMessage` 函数，后期更新将在内部修改进行安全性判定