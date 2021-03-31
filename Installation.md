If you have issues during installation, then here is troubleshooting wiki:

https://github.com/pythonnet/pythonnet/wiki/Troubleshooting-on-Windows,-Linux,-and-OSX

## PyPI

`pip install pythonnet`

See https://pypi.python.org/pypi/pythonnet. Wheels on Windows are available.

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

## Windows binaries from master or pull requests

- https://ci.appveyor.com/project/pythonnet/pythonnet/branch/master

Select `job name` ⇒ `artifacts`

## nuget

We do not provide support for unofficial forks of Python.NET.

The official NuGet package (3.0 preview for Python 3.x) is available:

[![universal 3.0 previews for Python 3.x on NuGet](https://img.shields.io/nuget/v/pythonnet)](https://www.nuget.org/packages/pythonnet/)

## conda (Anaconda)

```bash
conda install -c conda-forge pythonnet
```
- https://anaconda.org/conda-forge/pythonnet

## Development

To install for development, check out the directory and run
```
python setup.py develop
# or
pip install -e .
```
for the initial setup and
```
python setup.py develop
```
for subsequent updates.