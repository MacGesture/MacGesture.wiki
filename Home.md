# MacGesture

Mac 下的鼠标手势软件，项目地址：[https://github.com/CodeFalling/MacGesture](https://github.com/mtjo/MacStroke/)

最新版本下载地址:https://github.com/MacGesture/MacGesture/releases/latest

支持任意手势版本:https://github.com/mtjo/MacStroke/

## 配置选项（欢迎完善）

程序运行后在menubar点击`Preferences`进入配置选项

### 通用选项
![image](https://cloud.githubusercontent.com/assets/5436704/14278826/5102c9c6-fb5c-11e5-9faa-20f5cd336913.png)

### 规则选项
![image](https://cloud.githubusercontent.com/assets/5436704/14278828/54fccc66-fb5c-11e5-88af-3bf17bc0776a.png)

- Gesture 为手势，UDLR分别对应上下左右。

- Filter 为该规则生效的目标程序包名过滤规则，是通配符格式，不同的通配符用 `|` 隔开，也可以点 pick 从当前运行的程序选取多个程序并生成对应的 filter， **`*`表示对所有程序都生效**。

- Action 为手势触发时的快捷键，点击捕获快捷键。

- Note 为手势的备注，可以在被识别时显示。

### 黑名单/白名单

感谢[[https://github.com/zhangciwu|@zhangciwu]]开发的这个实用功能。

FIXME 增加对这个功能的说明


## 问答
**若是Bug反馈请至[[https://github.com/CodeFalling/MacGesture/issues]]提交issue**

任何问题可以编辑这里。

### 如何备份配置

配置文件实际上全部在 `~/Library/Preferences/com.codefalling.MacGesture.plist`，但是plist的替换和编辑需要遵循一定步骤，参见 https://manytricks.com/blog/?p=3049。

## 期望加入的功能或者改进（欢迎编辑）

- 改进界面

- 国际化（中文）

- 支持斜线操作

- pick时勾上已经存在filter里的程序，以及增加“全选”

- 添加配置导入/导出功能

- 改善 rules 的点击体验（目前不易选中）

- 添加 AppleScript 支持，以及通过gist/github分享等

- 希望能参考Easystroke 完全自定义手势 (已解决https://github.com/mtjo/MacStroke/)

- Go bigger点击之后,窗口会变大,再点击变回来,这时候文字应该变成Go smaller更合适点


FIXME 增加更多