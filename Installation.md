If you have issues during installation, then here is troubleshooting wiki:

https://github.com/pythonnet/pythonnet/wiki/Troubleshooting-on-Windows,-Linux,-and-OSX

## PyPI

`pip install pythonnet`

See https://pypi.python.org/pypi/pythonnet. Platform-independent precompiled wheels are available.

## GitHub installation from master branch

`pip install git+https://github.com/pythonnet/pythonnet`

or download the zip archive of master branch (or run `git clone https://github.com/pythonnet/pythonnet`) 
and run these commands from unzipped directory:

```
pip install .
```
or from pull requests, e.g.:

```
pip install git+https://github.com/yagweb/pythonnet@add_scope
```

## nuget

We do not provide support for forks of Python.NET. The official NuGet package is available at:

https://www.nuget.org/packages/pythonnet/

## conda (Anaconda)

```bash
conda install -c conda-forge pythonnet
```
- https://anaconda.org/conda-forge/pythonnet

## Development

To install for development, check out the directory and run
```
pip install -e .
```