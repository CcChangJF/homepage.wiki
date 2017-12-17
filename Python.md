#### pdb 调试
- python -m pdb file_name.py
- 常用参数
  + n next, 单步运行
  + s step  单步运行（会进入函数内部）
  + b 10  breakpoint 在第10行设置断点
  + b    查看断点号
  + cl 2 删除第二个断点
  + c clear 跳转到断点处
  + p print $var  打印变量
  + l list   查看代码运行处的上下文

#### 单双引号混用的场景
- 使用''''''， 规避转义符号带来的代码不可读性。
- 使用r'string' 自动转义字符串中的特殊字符
```python
''' any string with 'single quote' or "double quote" and end. '''
```
#### python多返回值
- python函数返回多个返回值的时候，实际上返回的是一个元组。
- 多个变量可以同时接收一个tuple，按照位置被赋值。 如果变量个数和元组个数不同，会抛出ValueError异常

#### *args 和 **kwargs的区别
- 两者均为可变参数
- args代表任意多个无名参数，是一个元组
- kwargs表示关键字参数，是一个字典
```python
def foo(*args, **kwargs):
    print args
    print kwargs
foo(1,2,3,4)    
#args:  (1, 2, 3, 4)
#kwargs:  {}
foo(a=1, b=2, c=3)
#args:  ()
#kwargs:  {'a': 1, 'c': 3, 'b': 2}
foo(1,2,3,4,a=1, b=2, c=3)
#args:  (1, 2, 3, 4)
#kwargs:  {'a': 1, 'c': 3, 'b': 2}
#foo('1',  2, 3, a=1, b=2, c=3, 4)
#args参数必须在kwargs参数之前，否则编译器会报错[SyntaxError: non-keyword arg after keyword arg]
```
#### 参数定义的顺序
- 必选参数、默认参数、可变参数和关键字参数。
- 注意：默认参数必须为不可变对象，如果是可变，会被记录而影响后续操作

#### 返回函数
- example
```python
def sum_fun(*args):
    def in_func():
        sum = 0
        for i in args:
            sum = sum + i
        return sum
    return in_func

call_fun = sum_fun(1,2,3,4,5)
print call_fun  #<function in_func at 0x024B6AB0>
print call_fun()  #15
```