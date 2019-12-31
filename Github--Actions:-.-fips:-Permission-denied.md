# Github  Actions: ./fips: Permission denied

## 搭了 action 脚本

```
name: CI

on:
  push:
    branches:    
      - master
jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v1
    - name: Run a one-line script
      run: echo Hello, world!
    - name: Run a multi-line script
      run: |
        ./fips_ build
```

git push 后报错：

```
 Run a multi-line script0s
##[error]Process completed with exit code 126.
Run cd src && ./fips build
  cd src && ./fips build
  shell: /bin/bash -e {0}
/home/runner/work/_temp/1ba39d1f-aa17-4728-aa2a-a5d8cf42a218.sh: line 1: ./fips: Permission denied
##[error]Process completed with exit code 126.
```

找到 [这里](https://github.com/actions/starter-workflows/issues/171) 来了

```
git update-index --chmod=+x fips
```