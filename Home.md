Welcome to the bosc wiki!

Pipenv Info:
https://thoughtbot.com/blog/how-to-manage-your-python-projects-with-pipenv

BottlePy:
https://bottlepy.org/docs/dev/

P5js:
https://p5js.org/learn/

IPython:
https://ipython.org/documentation.html

### Get started with a new environment

```git clone git@github.com:benthomasson/bosc.git bosc2
cd bosc2
git branch -a
git checkout ben
pipenv --three
pipenv install
pipenv shell
pip install -e .

```


### Add a missing dependency

```
pipenv install greenlet
```


### run_server
```
run_server
open http://localhost:8080/static/index.html
```


### pkg_resources

https://setuptools.readthedocs.io/en/latest/pkg_resources.html#package-discovery-and-resource-access-using-pkg-resources

```
```

### dev requirements

```
pipenv install --dev -r requirements_dev.txt
````

### Add a package to the dev environment

```
pipenv install --dev ipython
```


### New Terminal Window

```
cd bosc2
pipenv shell 
```


### WTF IPython

```
which ipython
# Returns this:
/Users/bthomass/env/bosc2-HDzNwp8l/bin/ipython
# copy/paste that into the terminal
/Users/bthomass/env/bosc2-HDzNwp8l/bin/ipython
ipython --version
7.4
ipython
# header should look like that:
Python 3.6.5 (default, May 31 2018, 15:01:05) 
Type 'copyright', 'credits' or 'license' for more information
IPython 7.4.0 -- An enhanced Interactive Python. Type '?' for help.

```

### IPython Magic Command

```
ipython
%logstart foo.py # interactive develop and save to a script
%ed # open your $EDITOR and then run the code when you save
%pwd
%ls
%cd /tmp
%cd -
```


### Vim

```
  syntax on
  filetype plugin indent on
  set nu
  syntax on
  set tabstop=4
  set expandtab
  set shiftwidth=4
  set softtabstop=4
  set ruler
  set hlsearch
  set noswapfile
  set wildignore=*.swp,*.bak,*.pyc,*.class
```