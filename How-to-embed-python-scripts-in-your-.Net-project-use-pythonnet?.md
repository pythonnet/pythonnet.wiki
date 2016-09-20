Firstly, you should install pythonnet by type in the command：`pip install pythonnet`.  
After that, you will find "Python.Runtime.dll" in you python directory.  
Then reference Python.Runtime.dll in your build environment.  
Finally, you can embed your python scripts by following code:      
`               PythonEngine.Initialize();  
IntPtr pythonLock = PythonEngine.AcquireLock();
                PythonEngine.RunSimpleString("import sys\n");
                PythonEngine.RunSimpleString("sys.path.append('D:\\project_home_path')\n");
                PyObject pModule = PythonEngine.ImportModule("MODULE");
                PyString model_path = new PyString("hello");
                var ret = pModule.InvokeMethod("METHOD", model_path);
                Console.WriteLine(ret);
                PythonEngine.ReleaseLock(pythonLock);
                PythonEngine.Shutdown();`
