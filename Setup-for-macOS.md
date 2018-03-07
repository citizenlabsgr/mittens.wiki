Confirm you have `make` installed:

```
$ make -v
```

Install `pyenv` to install Pythons:

```
$ brew install pyenv
```

Install `nodenv` to install Nodes:

```
$ brew install nodenv
```

Add the following lines to your shell profile (likely `.bashrc` or `.zsrch` in your home directory):

```
eval "$(pyenv init -)"
eval "$(nodenv init -)"
```

Install Python:

```
$ pyenv install 3.6.3
$ pyenv global 3.6.3
$ python --version
```

Install `pipenv`:

```
$ brew install pipenv
$ pipenv --version
```

Install Node:

```
$ nodenv install 8.0.0
$ nodenv global 8.0.0
$ node --version
```

Install Yarn:

```
$ npm install -g yarn
$ yarn --version
```

Install PosgreSQL:

```
$ brew install postgresql
$ brew services start postgresql
```
