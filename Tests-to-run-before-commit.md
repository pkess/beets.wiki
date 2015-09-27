Running
```
tox
```
before your commit will extend to all tests also done by travis

tox will expand to run
```
nosetests
tox -e flake8
```

and more