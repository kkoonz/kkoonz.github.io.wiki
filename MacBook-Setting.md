## 설정

MacOS Ventura 13.1 기준

* 런치패드 단축키
    * ~~"시스템 설정 > 키보드 > 키보드 단축키 > Launchpad 및 Doc > Launchpad 보기" : Option + Command + L~~
    * [Globe + Shift + A] 가 기본 (Globe + A 는 Dock Show/Hide, 그런데 자동 숨김 때문인지 2번 눌러야 정상 동작)
* 이모지 선택 제거
    * "시스템 설정 > 키보드 > (지구본) 키를 누를 때 실행할 동작" : off
* 트랙패드 제스쳐 추가
    * "시스템 설정 > 트랙패드 > 추가 제스처 > 페이지 쓸어넘기기" : 두 손가락으로 좌우로 스크롤하기
* 마우스 스크롤 방향
    * 설정 > 마우스 > 자연스러운 스크롤 : off
* 시리 끄기
    * "시스템 설정 > Siri 및 Spotlight > Siri에게 요청하기" : off
* Spotlight 정리
    * "시스템 설정 > Siri 및 Spotlight > 검색결과"
        * "계산기, 시스템 설정, 응용 프로그램, 폴더" : on
        * 나머지 모두 off
* 에너지 모드
    * "설정 > 전원 어댑터 연결 시" : 고성능
* 잠자기 해제
    * "설정 > 전원 > 옵션 > 디스플레이가 꺼져있을 때 전원 어댑터 ~~ 잠자지 않게 하기" : on
* Finder 경로보기
    * "보기 > 경로 막대 보기" 
    * "보기 > 상태 막대 보기" 
* [Dock 표시 속도 변경](https://macnews.tistory.com/3068)  
    바로 뜨게 변경
    ``` shell
    $ defaults write com.apple.dock autohide -bool true && defaults write com.apple.dock autohide-delay -float 0 && defaults write com.apple.dock autohide-time-modifier -float 0 && killall Dock
    ```
    원복
    ``` shell
    $ defaults delete com.apple.dock autohide && defaults delete com.apple.dock autohide-delay && defaults delete com.apple.dock autohide-time-modifier && killall Dock
    ```
    혹은 별도 앱([Dockey](https://dockey.publicspace.co/)) 설치
* CPU 모니터링 - "활성 상태 보기"
    * Dock 아이콘 - CPU 사용량 보기
    * https://support.apple.com/ko-kr/guide/activity-monitor/actmntr43452/mac
* 알림창 버그 초기화
    ``` shell
    $ sfltool resetbtm
    ````
* 메뉴 바 아이콘 숨기기
    * Hidden Bar 나 Dozer 애플리케이션 설치로 해결
    * https://github.com/dwarvesf/hidden
* 한글 마지막 글자 씹히는 문제 해결
    * 키보드 > 텍스트 입력 > 입력소스 > 편집 > 맞춤법자동수정: 해제
* 팀즈 한글 입력 문제 해결
    * 팀즈 설정 -> 일반 -> 언어 키보드 -> 맞춤법 검사 사용을 비활성화 
* 한글 전환 단축키 변경
    * Caps lock 변경이 VMWare 내에서 오동작하는 경우가 많아 Windows 와 동일하게 Shift+Space 로 변경
        * ~/Library/Preferences/com.apple.symbolichotkeys.plist 파일 오픈 (Xcode or BBEdit 로 열 수 있음)
        * <key>61</key> 하위 값 중 <integer>1048576</integer> -> <integer>131072</integer> 로 변경
        * OS 재부팅
    * https://macnews.tistory.com/3736

## 개발 환경

* [개발환경 구축](/kkoonz/fullstack/wiki/MacOS-Development-Environment)

## 앱들

* Chrome - 브라우저 - 결론은 역시 Chrome (Free)
    > https://www.google.com/chrome/
* VSCode - 에디터 - Code editing. Redefined. (Free)
    > https://code.visualstudio.com/
* Options+ - 로지텍 마우스 관리 (Free)
    > https://www.logitech.com/ko-kr/software/logi-options-plus.html
    > https://prosupport.logi.com/hc/en-us/articles/10991109278871-Logitech-Options-Offline-Installer
* ~~Spectacle(deprecated) - 화면 분할 - Move and resize windows with ease (Free)~~
    > https://www.spectacleapp.com/
* Rectangle - 화면 분할 - Move and resize windows in macOS using keyboard shortcuts or snap areas
    > https://rectangleapp.com/
* Brother iPrint&Scan (Free)
    > https://apps.apple.com/kr/app/brother-iprint-scan/id1193539993?mt=12
Brother iPrint&Scan
    > https://support.brother.com/g/b/downloadtop.aspx?c=kr&lang=ko&prod=dcpt520w_all
* Terminus - SSH Client (Paid)
    > https://apps.apple.com/kr/app/termius-ssh-sftp-client/id1176074088?mt=12
* BetterDisplay - 외장모니터 폰트 문제 해결 - [더미리뷰](https://www.itworld.co.kr/tags/34194/M1/216504) [리뷰영상](http://www.enuri.com/knowcom/detail.jsp?kbno=2851054) (Paid)
    > https://github.com/waydabber/BetterDisplay
* Typora - Markdown Editor (Paid)
    > https://typora.io/
* MarkText - Markdown Editor (Free)
    > https://github.com/marktext/marktext
* IINA - 동영상 플레이어 (Free)
    > https://www.iina.io/
* iterm2 - iTerm2 is a replacement for Terminal and the successor to iTerm.
    > https://iterm2.com/index.html
* Oh My Zsh - Oh My Zsh is a delightful, open source, community-driven framework for managing your Zsh configuration. 
    > https://ohmyz.sh/

## 참고 사이트

* [미술팀장님께 바치는 맥북세팅](https://blog.naver.com/satusfree5/222867973731)