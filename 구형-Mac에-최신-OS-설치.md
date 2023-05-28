## OpenCore Legacy Patcher

### 준비물

* OS 설치용 USB메모리 or 외장HDD or 외장SSD
* 설치 프로그램
    > https://dortania.github.io/OpenCore-Legacy-Patcher/

### 과정

1. OpenCore Legacy Patcher 다운
1. OCLP 실행 후 MacOS Installer 설치 (iMac 2014 late는 13.1 까지만 설치됨, 이후 버전은 부팅 시 오류)
1. USB에 다운받은 이미지 복사
1. OCLP 세팅에서 타겟 모델 변경 (Model Identifier: iMac14,4)
1. OpenCore Install to USB
1. USB 꼽고 Option 키 누른 상태로 부팅
1. USB의 EFI 선택
1. 인스톨 벤츄라 선택
1. SSD에 OS 설치
1. 부팅 후 OCLP 다운로드
1. Post Install Volume Patches 실행

### 설치

* [Download and build macOS Installers](https://dortania.github.io/OpenCore-Legacy-Patcher/INSTALLER.html)
* [Building and installing OpenCore](https://dortania.github.io/OpenCore-Legacy-Patcher/BUILD.html)
* [Booting OpenCore and macOS](https://dortania.github.io/OpenCore-Legacy-Patcher/BOOT.html)
* [Post-Installation](https://dortania.github.io/OpenCore-Legacy-Patcher/POST-INSTALL.html)