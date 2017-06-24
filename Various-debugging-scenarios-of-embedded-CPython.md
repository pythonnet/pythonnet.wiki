1. Attach Python debugger engine to Python code embedded with pythonnet:

2. Attach 




`Program.cs`

```csharp
using System;
using Python.Runtime;
using System.Diagnostics;
using System.Threading;

namespace mixedmode
{
    class Program
    {
        static void Main(string[] args)
        {
            dynamic res;
            using (Py.GIL()) {
                Console.WriteLine("embedded Python engine");
                dynamic sys = Py.Import("sys");
                Console.WriteLine("import Python sys module");
                sys.path.append(@"C:\Users\denis\Dropbox\pythonnet");
                dynamic pymod = Py.Import("mixedmode");
                Console.WriteLine("Imported testing module");
                //AttachDebugger(); // enable this for mixed-mode debugging
                res = pymod.pyfunc();
            }
            Console.WriteLine(res);
        }
        static void AttachDebugger()
        {
            Console.WriteLine("waiting for .NET debugger to attach");
            while (!Debugger.IsAttached)
            {
                Thread.Sleep(100);
            }
            Console.WriteLine(".NET debugger is attached");

        }
    }
}
```



`mixedmode.py`

```python
DEBUG=2 # 0 - mixed-mode cross-language debugger
        # 1 - attach Python debugger
        # 2 - ptvsd remote debugging

if DEBUG==1:
    import sys
    import time
    while not sys.gettrace():
        time.sleep(0.1)

elif DEBUG==2:
    import ptvsd
    ptvsd.enable_attach('clr')
    ptvsd.wait_for_attach()

def pyfunc(args=None):
    if args:
        return args
    else:
        return "testing"
```