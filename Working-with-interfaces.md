# Calling methods of explicitly implemented interfaces

If a class implements an interface explicitly, you will have to "cast" an object to that interface in order to before its methods. Consider the following C# code:

```C#
namespace Example {
  interface IExplicit {
    int Add(int a, int b);
  }

  public class ExplicitImpl : IExplicit {
    int IExplicit.Add(int a, int b) {
      return a + b;
    }
  }
}
```

The following example demonstrates how to call `Add`:
```python
from Example import IExplicit, ExplicitImpl

impl = ExplicitImpl()

# Wont work:
impl.Add(1, 2)

# Does work:
ifc = IExplicit(impl)
ifc.Add(1, 2)
```

TODO: Describe how to use `__implementation__` and `__raw_implementation__`.