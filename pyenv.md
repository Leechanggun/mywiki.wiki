mac os 기준으로 정리함
1. pyenv install <br>

`$brew update`<br>
`$brew install pyenv`<br>

path설정 <br>
`$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile` <br>
`$ echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile` <br>
`$ echo 'eval "$(pyenv init -)"' >> ~/.bash_profile` <br>
`$ source ~/.bash_profile` <br>

사용법<br>
`$ pyenv install 3.6.0` <br>

2. virtualenv install </br>

`$ brew install pyenv-virtualenv`<br>
`$ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bash_profile`<br>

사용법<br>
`$pyenv virtualenv {버전} {환경명}`<br>

3. autoenv install </br>

`$brew install autoenv`<br>
`$echo 'source /usr/local/opt/autoenv/activate.sh' >> ~/.bash_profile`<br>
.env 파일 작성하여 사용<br>

