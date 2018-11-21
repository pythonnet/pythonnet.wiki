dll name : YctxKj.Card.Interpreter.dll

1.
`ret = clr.FindAssembly('YctxKj.Card.Interpreter')`
if return value 'ret' is None, don't find this dynamic libray.

2. import this namespace
`from YctxKj.Card.Interpreter import *`

3. print this assemblies ,when dll be loaded.
```c#
lt = clr.ListAssemblies(False)

for i in range(lt.Length):
    print('%d = %s' % (i,lt[i]))
```