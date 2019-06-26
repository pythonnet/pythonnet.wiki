## Overriding `__getattr__` and `__setattr__`

To override Python's `__getattr__` and/or `__setattr__`, implement `IGetAttr` and/or `ISetAttr` interfaces like this:

```csharp
class Overloaded: IGetAttr, ISetAttr
{
    public int Value { get; private set; }

    public bool TryGetAttr(string name, out PyObject value) {
        value = "This attribute does not exist".ToPython();
        return true;
    }

    public bool TrySetAttr(string name, PyObject value) {
        this.Value = value.As<int>();
        return true;
    }
}
```

```python
o = Overloaded()
print(o.non_existent_member) # prints 'This attribute does not exist'
o.set_non_existent = 42 # sets o.Value to 42 via TrySetAttr
```

Here, `TryGetAttr` will be called by Python.NET if Python can not find an attribute (any C# member, e.g.: field, property, method or event) with a specified name.

`TrySetAttr` will always be called even if member already exists. So implementing code should return `false` for existing members to preserve original behavior.