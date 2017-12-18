### The parameters of *args and **kwargs
- Frequently, you want to have a function that you are not sure the number of the parameters.【不确定参数的个数】
- This is time when *args and **kwargs works.
- *args represent the tuple, list of arguments. 【元组，参数为单个参数】
- **kwargs represent the dictionary. 【字典，参数为key-pair对】

#### The difference between *args and **kwargs
- The number of both params is unlimited. 【两者均为可变参数】
- args is a list. 【args代表任意多个无名参数，是一个元组】
- kwargs is a dictionary.【kwargs表示关键字参数，是一个字典】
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

#### The use of the args and kwargs
- when you have a list/tuple/dictionary, you want to pass to a function

#### Example
```python
def print_arg(*args, **kwargs):
    print args
    print kwargs

list1 = [1,2,3,4]
dic1 = {'a': 1, 'b': 2}

#print_arg(list1)
#Error: 

```