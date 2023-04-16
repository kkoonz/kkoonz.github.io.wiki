# Raspberry Pi OS

라즈베리파이에 올라가는 데비안 계열의 리눅스 설치 및 초기 설정 방법을 알아봅니다.

## 이미지 다운로드 & 굽기

라즈베리파이 공식 홈페이지에서 데비안 리눅스 계열의 라즈비안 OS 이미지를 다운 받을 수 있습니다.

GUI 프로그램이 포함된 Desktop 버전과 서버용으로 쓸 수 있는 Lite 버전을 다운로드 받을 수 있는데, 서버용으로 사용할 것이므로 Lite 버전을 다운로드 받습니다.

> 다운로드: https://www.raspberrypi.org/downloads/raspbian/
>
> (2018-06-15 기준 RASPBIAN STRETCH 4.14 버전을 다운로드 받았습니다.)

다운받은 파일은 zip으로 압축되어있습니다. 이를 압축해제하여 이미지 파일(2018-04-18-raspbian-stretch-lite.img)을 준비합니다. 

라즈베리파이에 구동가능하도록 SD 카드에 해당 이미지를 Burning 하기 위해서는 [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) 프로그램을 이용할 수 있습니다. 소스포지에서 해당 프로그램을 다운로드 받아 설치하고 실행합니다. Image File에 다운받은 이미지를 선택하고 SD 드라이브를 선택하여 Write 하면 SD 메모리 카드에 라지비안 OS가 생성됩니다. 이 이미지를 그대로 라즈베리파이의 SD 리더기 구분에 꼽고 전원을 넣으면 OS 준비가 끝납니다.



## 네트워크 세팅

서버로 사용하기 위해서는 SSH로 접속이 가능해야합니다. 보안을 위해 SSH 포트가 기본으로 막혀있어 이를 해제하기 위하여 OS 부팅 후 아래 폴더에 ssh 라는 파일을 만들어주면 재부팅 시 SSH 포트가 기본으로 열리게 됩니다.

```shell
$ sudo touch /boot/ssh
```

혹은 이미지 파일의 /boot 파티션 안에 ssh 파일을 만들어 넣어도 됩니다. 맥 등 유닉스 계열의 운영체제에서는 SD카드 전체가 읽히겠지만, 윈도우에서는 boot 파티션만 읽기가 가능합니다. 해당 파티션 안에 ssh 파일을 만들어 넣어도 동일한 효과를 볼 수 있습니다.

유사 방법으로 Wifi 도 활성화 할 수 있습니다. 관련 내용은 아래 링크에서 확인 가능합니다.

* [How to enable SSH on Raspbian without a screen](https://howchoo.com/g/ote0ywmzywj/how-to-enable-ssh-on-raspbian-without-a-screen)

* [How to set up WiFi on your Raspberry Pi without a keyboard or monitor (or ethernet)](https://howchoo.com/g/ndy1zte2yjn/how-to-set-up-wifi-on-your-raspberry-pi-without-ethernet)

  ```shell
  $ sudo touch /boot/wpa_supplicant.conf
  ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
  network={
      ssid="YOUR_NETWORK_NAME"
      psk="YOUR_PASSWORD"
      key_mgmt=WPA-PSK
  }
  ```

준비가 되고 라즈비안을 재시작하면 SSH Client를 이용하여 접속이 가능합니다. SSH Client는 무료로 사용할 수 있는 Putty나 평가판 XShell 등을 이용할 수 있으며, 기본 계정은 아래와 같습니다.

> User : pi
>
> Password : raspberry

로그인 후 제일 먼저 할 일은 root 계정인 pi 유저의 비밀번호를 변경하는 일입니다.

```shell
$ passwd
Changing password for pi.
(current) UNIX password: 
Enter new UNIX password: 
Retype new UNIX password: 
```

root 계정은 권한이 막강하기에 일반 유저 계정을 생성하고 root는 SSH 접속이 안되도록 처리하는 것이 바람직 합니다. 이에 개인 계정을 생성하고 해당 계정으로 로그인 후 sudo 명령어를 이용하여 root 권한을 획득하도록 세팅하는 것을 추천합니다.

```shell
$ sudo adduser alice
$ sudo adduser alice sudo
```

pi 계정은 로그아웃 후 alice 계정으로 재 로그인 후 권한을 확인한 후 이상이 없다면 pi 계정을 삭제합니다.

```shell
## login alice ##

$ sudo su
$ sudo deluser pi
```

이외에 SSH로 접속 가능한 계정을 제어하거나 sudo 명령어 실행 시 비밀번호를 물어보게 하는 등의 추가 보안 조치는 아래 공식 매뉴얼을 참고하면 됩니다.

> [SECURING YOUR RASPBERRY PI](https://www.raspberrypi.org/documentation/configuration/security.md)

보안 조치가 끝났다면 .profile 을 수정하여 많이 사용하는 단축 명령어 등을 추가하고 준비를 마칩니다.

```shell
$ vi ~/.profile
alias ll='ls -al'
```



## 파이썬 & Django 설치

파이썬 3를 이용하여 서비스를 운영하기 위해서 pip3 와 virtualenv 를 설치합니다.

```shell
$ sudo apt update
$ sudo apt install python3-pip
## pip3 설치중 ##
$ pip3 -v
pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.5)
$  sudo apt-get install python3-venv
```

기본적으로 라즈비안에 파이썬 2.7 과 파이썬 3.5 버전이 설치되어있습니다만, 만약 최신 버전인 3.6을 설치하고자 한다면 아래 URL을 참고하여 다운로드 후 컴파일하여 설치하면 됩니다.

> [Installing Python 3.6 on Raspbian](https://gist.github.com/dschep/24aa61672a2092246eaca2824400d37f) / 
> [How to install Python 3.7 on Raspberry Pi](https://www.ramoonus.nl/2018/06/30/installing-python-3-7-on-raspberry-pi/)

Virtual enviornment 환경 내에서 Django 프레임워크를 설치해보겠습니다.

```shell
$ . ~/django/bin/activate
$ pip3 install django
```

이후 Django를 이용한 웹 프로그램 개발은 "바로 쓰는 장고"를 참고바랍니다. 



## Nginx & PHP 설치

Nginx 설치 역시 apt 를 이용해서 간단히 진행할 수 있습니다.

```shell
$ sudo apt install nginx php-fpm
```

설치가 완료되면 Nginx가 자동으로 기동되며 80 포트로 서비스가 시작됩니다.

PHP 사용을 위하여 기본 설정을 몇가지 변경합니다.

```shell
$ sudo nano /etc/nginx/sites-available/default
        # 44라인 index.php 추가
        index index.html index.htm index.php;
        
        # 56라인 ~ 63라인 주석 제거
        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
        }
```

php 확장자 없이 처리하기 위해 rewrite 조건 추가

```
        location / {
                # try_files $uri $uri/ =404;
                try_files $uri $uri/ @rewrite;
        }
        location @rewrite {
                rewrite ^(.*)$ $1.php last;
        }
```

사용 편의를 위하여 /var/www 를 개인 계정 아래로 옮기고 Symbolic Link 를 추가합니다.

```shell
$ sudo mv -f /var/www ~
$ sudo ln -s ~/www /var/
$ sudo /etc/init.d/nginx restart
$ cat > ~/www/html/index.html
<?php phpinfo(); ?>
```

재시작 후 브라우저를 이용하여 80포트를 호출하면 설치된 PHP 버전을 확인할 수 있습니다. 


## USB 마운트

```shell
$ fdisk -l | grep sda
#sda1 확인
$ mkdir /mnt/usb_128GB
$ chown kkoon:kkoon /mnt/usb_128GB/
$ mount -t ntfs -o uid=kkoon,gid=kkoon /dev/sda1 /mnt/usb_128GB
modprobe: ERROR: ../libkmod/libkmod.c:586 kmod_search_moddep() could not open moddep file '/lib/modules/5.10.17-v7l+/modules.dep.bin'
modprobe: FATAL: Module fuse not found in directory /lib/modules/5.10.17-v7l+

ntfs-3g-mount: fuse device is missing, try 'modprobe fuse' as root
```

apt upgrade로 부트로더가 변경되면 위처럼 마운트가 안될 수 있음
아래 명령어로 boot 재설치 후 마운트 정상적으로 됨

```
$ sudo umount /boot
$ sudo mount /dev/mmcblk0p1 /boot
$ sudo apt install --reinstall raspberrypi-bootloader
$ sudo reboot
```

### fstab 설정

/etc/fstabs
```
$ fdisk -l                #디바이스 확인
$ sudo blkid /dev/sda1    #UUID 확인
$ sudo vi /etc/fstabs     #아래 내용추가
UUID=75d9e2ab-1eea-49c2-a16f-22e6bf82fd45 /mnt/usb_600GB ext4 defaults 0 0
```


## vsftpd 설정

```
$ sudo apt install vsftpd
```

/etc/vsftpd.conf

```
anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
dirmessage_enable=YES
xferlog_enable=YES
connect_from_port_20=YES
xferlog_file=/var/log/xferlog
xferlog_std_format=YES
chroot_local_user=YES
listen=YES
pam_service_name=vsftpd
userlist_enable=NO
tcp_wrappers=YES
allow_writeable_chroot=YES
```

```
$ sudo service vsftpd restart
$ sudo service vsftpd status
```


## 유저 추가/삭제

```shell
$ sudo useradd -d /home/usr00 -m -p 'encrypted password' usr00
$ sudo userdel usr00
$ sudo rm -rf /home/usr00
```