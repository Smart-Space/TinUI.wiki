# 简单示例
## 创建以TinUI为主控件的tkinter界面
本文只作为简单介绍，也就是TinUI最基本的使用方式。

```python
from tkinter import Tk
from tinui.TinUI import TinUI #导入TinUI

def dop(cont):#处理输入框返回事件
    print(f'输入框内容为：{cont}')

r=Tk()
r.geometry('500x500+10+10')

ui=TinUI(r)
ui.pack(fill='both',expand=True)#填充窗口

#绘制若干个按钮
ui.add_button((5,5),text='one')
ui.add_button((55,5),text='two1')
ui.add_button((55,40),text='two2')
ui.add_button((110,5),text='three')

#绘制一个输入框，并绑定到处理函数：dop
ui.add_entry((5,180),350,'这里用来输入',command=dop)

r.mainloop()
```
> 以上是一段简单的代码。  
> 全部控件的使用见TinUI.py尾部范例。

## 使用TinUIXml
详见[博客文章](https://blog.csdn.net/tinga_kilin/article/details/122845940)。