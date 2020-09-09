**信号和槽**
* 类似于观察者模式：观察者模式定义了一对多的依赖关系，当一个对象改变时，它的所有依赖者都会收到通知并自动更新。
* connect():连接信号和槽
  * 自动连接：信号发送者与接收者处于同一线程，工作方式与直接连接相同。否则与排队方式相同
  * 直接连接：信号发出后，槽函数被立即调用，emit语句后的代码将在所有槽函数执行完毕后执行，类似于函数调用
  * 排队方式连接：信号发出后，排队到信号队列中，需等到接收对象所属线程的事件循环取得控制权时才取得该信号，调用相应的槽函数。emit语句将在信号发出后立即被执行。类似于消息通信，异步执行。
* moc(元对象编译器)：QT在交给标准编译器之前，先使用moc分析（QOBJECT，signals,slots），moc中包含信号和槽的名字以及指向这些函数的指针。
* QT WidgetS Application qmake(build system) 

**控件**
* layouts(布局): vertical(horizontal、grid、form) layout
* spacers(间隔): vertical(horizontal) spacer
* buttons: pushbutton/check box
* Item Views:Table view
* Item Widgets:Table widget
* Containers:scroll area、tab widget、Dock Widget
* Input Widget:combo Box、Line Edit、Text Edit
* Display Widgets:Label、Text Browser 

**MDI Area**
* 在主窗口可以同时创建多个同类型MDI子窗口，这些 MDI 子窗口在主窗口里显示，并共享主窗口上的工具栏和菜单等操作功能

**QSS文件**
* 设计界面 color background