# 맥에서 파이썬 실행환경 설치

## Brew 설치

Brew는 macOS 용 패키지 관리자 프로그램으로 터미널에서 간단한 명령어로 여러 프로그램을 설치합니다.

URL: https://brew.sh/ko/

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## pyenv 설치

pyenv는 macOS 내에서 여러 버전의 파이썬을 설치하고 관리할 수 있도록 돕는 프로그램입니다.

참고: https://velog.io/@todaybow/pyenvpyenv-virtualenv

```
$ brew install openssl readline sqlite3 xz zlib
$ brew install pyenv
$ brew install pyenv-virtualenv
```

pyenv 설정 추가

참고: https://github.com/pyenv/pyenv

```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init - zsh)"' >> ~/.zshrc
```

## python 설치

stable release를 설치하면 되며, 3.11 버전 이후 인터프리터 성능이 눈에 띄게 향상되었다고 하니 11버전 이상을 설치하면 됩니다.
pyenv 를 이용하면 해당 버전의 최신 릴리즈를 다운로드합니다.

```
$ pyenv install -v 3.11
$ pyenv install -v 3.14
$ pyenv global 3.14
```