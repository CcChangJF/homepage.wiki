#### pdb 调试.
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