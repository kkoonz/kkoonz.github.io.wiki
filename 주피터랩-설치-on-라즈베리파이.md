# 주피터랩 설치 on 라즈베리파이



## 설치

```
$ sudo apt-get update
$ sudo apt install python3-pip python3-dev
$ sudo pip3 install jupyterlab
$ jupyter lab --generate-config
```

비밀번호생성

```
$ python3
>> from notebook.auth import passwd
>> passwd()
>> Enter password: 
>> Verify password: 
'argon2:...'
>> exit()
```

설정파일 수정

```
$ mkdir /home/kkoon/workspace
$ vi ~/.jupyter/jupyter_lab_config.py
...
c.NotebookApp.allow_origin='*'
c.NotebookApp.ip='0.0.0.0'
c.NotebookApp.port=8888
c.NotebookApp.open_browser=False
c.NotebookApp.password = 'argon2:...'
c.NotebookApp.notebook_dir='/home/kkoon/workspace'
```

실행

```
$ jupyter lab
```

서비스 등록

```
$ sudo vi /etc/systemd/system/jupyter.service
[Unit]
Description=Jupyter Lab
[Service]
Type=simple
PIDFile=/run/jupyter.pid
ExecStart=/bin/bash -c "jupyter lab"
User=kkoon
Group=kkoon
WorkingDirectory=/home/kkoon/workspace
Restart=always
RestartSec=10
[Install]
WantedBy=multi-user.target
$ sudo systemctl start jupyter.service #서비스 시작
$ sudo systemctl enable jupyter.service #서비스 자동 실행 등록

#참고
$ sudo systemctl daemon-reload #데몬 재시작
$ systemctl list-units --type=service #서비스 목록
```

nginx 프록시 설정

```
$ sudo vi /etc/nginx/sites-available/default
server {
        ...
        location /jupyter {
                proxy_pass http://localhost:8888/jupyter;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                proxy_set_header Origin "";
        }
}
$ sudo /etc/init.d/nginx restart
```

주피터랩 base url 변경

```
$ vi ~/.jupyter/jupyter_lab_config.py
...
c.NotebookApp.base_url='jupyter'
$ sudo systemctl restart jupyter.service
```





