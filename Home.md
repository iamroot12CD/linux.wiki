====== Linux Kernel Study 12차 Team D ======

이 스터디는2015년 4월 23일 ARM용 Linux kernel을 분석하기 위해 시작하였습니다.

  * [[http://www.yes24.com/24/goods/12982537 | UNIX V6로 배우는 커널의 원리와 구조]] - 2015.04.30 ~ 2015.07.11
  * [[http://www.yes24.com/24/goods/16040426 | 리눅스 커널 내부 구조]] - 2015.07.18 ~ 2015.08.15
  * [[http://www.iamroot.org/xe/Kernel_10_ARM/102209 | ARM SYSTEM DEVELOPER'S GUIDE 요약본 ]] - 2015.08.22 ~ 2015.8.22
  * [[http://kernel.bz/news/detail.php?news_id=17 | 리눅스 커널4.0 소스설명 및 포팅방법 세미나 참석]] - 2015.08.29
  * 리눅스 커널 4.1.x 소스 분석 - 2015.08.29 ~
// //

----


===== Study History =====
^   주차     ^    날짜       ^        인원수       ^     장소       ^       스터디 내용         ^  진도  ^
|  [[ | 020]]  |  2015.09.05  |  20명  |  [[http://kernel.bz | 커널연구회]]  |    |    |
|  [[http://www.iamroot.org/xe/FreeBoard/294493 | 019]]  |  2015.08.29  |  21명  |  [[http://kernel.bz | 커널연구회]]  |  디바이스 트리 세미나, 환경설정  | git 사용방법, vim 설정및 사용방법  |
|  [[http://www.iamroot.org/xe/FreeBoard/294079 | 018]]  |  2015.08.22 |  19명  |  [[http://kernel.bz | 커널연구회]]  |  ARM SYSTEM \\ DEVELOPER'S GUIDE 요약본  |(1p ~ 70p) - 미완료 |
|  [[http://www.iamroot.org/xe/FreeBoard/293821 | 017]]  |  2015.08.15  |  15명  |  경기대학교 제2공학관  |  리눅스 커널 내부구조(완료)  |~ 9. 네트워킹(189p~247p) |
|  [[http://www.iamroot.org/xe/FreeBoard/293426 | 016]]  |  2015.08.08  |  15명  |  경기대학교 제2공학관  |  리눅스 커널 내부구조  |~ 6. 인터럽트와 트랩 그리고 시스템 호출(111p~187p) |
|  015  |  2015.08.01 |  하계 휴가  ||||
|  [[http://www.iamroot.org/xe/FreeBoard/292490 | 014]]  |  2015.07.25 |  18명  |  경기대학교 제2공학관  |  리눅스 커널 내부구조  |~3.3 슬랩할당자(75p ~ 109p) |
|  [[http://www.iamroot.org/xe/FreeBoard/292032 | 013]]  |  2015.07.18 |  12명  |  경기대학교 제2공학관  |  리눅스 커널 내부구조  |0 ~ 3.6 (9p~75p) |
|  [[http://www.iamroot.org/xe/FreeBoard/291365 | 012]]  |  2015.07.11 |  18명  |  [[http://goo.gl/maps/okBnV | 어쩌면 사무소]]  |  UNIX V6  |~ 14. 시스템 부팅 (396p~469p 완료) |
|  [[http://www.iamroot.org/xe/FreeBoard/291177 | 011]]  |  2015.07.04 |  19명  |  성균관대 자연과학캠퍼스 \\ 제2공학관 26310호  |  UNIX V6  |~ 11. 파이프 (326p~394p) |
|  [[http://www.iamroot.org/xe/FreeBoard/290784 | 010]]  |  2015.06.27 |  20명  |  서울대학교 \\ 자연과학대학(25동) 104호  |  UNIX V6  |~ 9.6 블록 디바이스의 블록할당 (262p~325p) |
|  [[http://www.iamroot.org/xe/FreeBoard/290355 | 009]]  |  2015.06.20 |  18명  |  광운대학교 \\ 비마관 427호  |  UNIX V6  |~ 7.블록 디바이스 서브시스템 (196~261p) |
|  008  |  2015.06.13 |  8명  |  당산동3가 22  |  휴식 결정 보충스터디 \\ UNIX V6  | ~ 3. 프로세스제어 (34~140p) |
|  007  |  2015.06.06    |  [[http://news.khan.co.kr/kh_news/khan_art_view.html?artid=201506081125392&code=900303 | 메르스 바이러스로 인한 휴식 결정]]  ||||
|  [[http://www.iamroot.org/xe/FreeBoard/288708 | 006]]  |  2015.05.30    |  35명  |  경기대학교 \\ 덕문관 5101  |  UNIX V6  |~ 5.5.2 grow()(~195p) |
|  [[http://www.iamroot.org/xe/FreeBoard/288019 | 005]]  |  2015.05.23    |  39명  |  안양대학교 \\ 수리관 404호  |  UNIX V6  |~ 4.3 요약(~157p) |
|  [[http://www.iamroot.org/xe/FreeBoard/287154 | 004]]  |  2015.05.16    |  37명  |  구로디지털단지 \\ 이앤씨 벤터드림타워2차 \\ B1 다목적세미나룸  |  UNIX V6  |~ 3.4.2 exec 시스템콜(~116p) |
|  [[http://www.iamroot.org/xe/FreeBoard/286679 | 003]]  |  2015.05.09    |  49명  |  구로디지털단지 \\ 이앤씨 벤터드림타워2차 \\ B1 다목적세미나룸  |  UNIX V6  |~ 3.3.8 switch()에서 돌아갈 위치 (~95page) |
|  [[http://www.iamroot.org/xe/FreeBoard/286026 | 002]]  |  2015.05.04    |  48명  |  성균관대\\ (명륜캠퍼스)  |  스터디 방향, 장소, 일정토의 \\ UNIX V6  |~ 3.2.2 부모 프로세서(~71page) |
|  [[http://www.iamroot.org/xe/Notice/280121 | 001]]  |  2015.04.23    |  ?명  |  NIPA 본원 5층\\ 대강당  |    Orientation  |

----

===== Study 내용 =====
==== 020차- 2015.09.05 ====
==== 019차- 2015.08.29 ====
  - 리눅스 설치
    - Vmware player 또는 Virtual Box 다운로드, 가상머신이 느리면 wubi사용 추천
    - 설치용 리눅스 이미지 다운로드 (ex. Ubuntu-12.04)
      * http://ftp.daum.net/
    - 설치 후 업데이트 설정
      * Alt + Ctrl + T 로 Terminal open
      * $update-manager 실행 
      * 오른쪽 밑 Setting -> Ubuntu Software -> Download from 에서 http://ftp.daum.net/ubuntu 설정후 저장
      * $sudo apt-get udpate
      * $sudo apt-get upgrade 
      * $sudo apt-get install build-essential vim 수행
  - 리눅스 소스 코드 다운
      * sudo apt-get install git
      * 계정 만들기 - https://github.com/
      * 본인의 github 계정으로 다음 url에 접속하셔서 fork - https://github.com/iamroot12D/linux
      * 소스를 다운 받을 폴더로 이동 후 $git clone <<url>>
  - 소스 분석을 위한 utility 설치
      * $sudo apt-get install ctags
      * 소스를 다운 받은 폴더로 이동
        * $make tags ARCH=arm
        * $make cscope ARCH=arm
      * tags 생성 확인을 위해 $find tags 후 출력 확인
      * $vi ~/.vimrc 파일을 열거나 없으면 만듬
      * set tags=/home/user/리눅스폴더/tags 추가

----
////
====== Unix V6 교재 ======

** 오역 및 오탈자 **
  * [[:스터디:Kernel 오리지널 스터디 12차 (D):UNIX V6 오역 및 오탈자]]
\\
** 함수 호출과 스택 구조, 스위칭 **
  * [[ http://fehead.tistory.com/199 | 함수 호출과 스택 구조 1]]
  * [[ http://fehead.tistory.com/200 | 함수 호출과 스택 구조 2]]
  * [[ http://fehead.tistory.com/201 | 함수 호출과 스택 구조 3]]
  * [[ http://fehead.tistory.com/202 | 함수 호출과 스택 구조 4 과 스위칭 힌트]]
  * [[ http://fehead.tistory.com/203 | Unix V6 함수 리턴과 스위칭 1]]
  * [[ http://fehead.tistory.com/204 | Unix V6 함수 리턴과 스위칭 2(완)]]






====== 참고 문서 ======
----
 ** ARM **
  * [[ http://www.iamroot.org/xe/Lecture/106464 | 2013.05.25 ARM 아키텍쳐 세미나 1차 pdf ]]
  * [[ http://www.iamroot.org/xe/Lecture/157895 | 2013.06.01 ARM 아키텍쳐 세미나 2차 pdf ]]
  * [[ http://www.iamroot.org/xe/Kernel_10_ARM/102209 | ARM SYSTEM DEVELOPER'S GUIDE 요약본 ]]

 ** 기타 **
  * [[ https://github.com/iamroot10a/references | iamroot arm10a 레퍼런스/매뉴얼 모음 ]]

====== 참고 URL ======
----
  * [[http://norus.tistory.com/38 | 우분투 14.04환경에서 qemu에 ARM리눅스 에뮬레이터 환경 만들기 - 노루]]
  * [[http://backlogtool.com/git-guide/kr/ | 누구나 쉽게 이해할 수 있는 Git 입문]]
  * [[http://lwn.net/ | LWN]]
  * [[https://lkml.org/ | LKML]]
  * [[http://www.makelinux.net/kernel_map/ | Linux Kernel Map]]
  * [[http://linux.die.net/ | Linux Documentation]]
  * [[http://iamroot.org/wiki/doku.php?id=%EC%8A%A4%ED%84%B0%EB%94%94:kernel_%EC%98%A4%EB%A6%AC%EC%A7%80%EB%84%90_%EC%8A%A4%ED%84%B0%EB%94%94_12%EC%B0%A8_a | kernel_오리지널_스터디_12차_A]]
====== Issues ======
----


====03주차 - 2015-05-09====

**함수 호출 과정과 스택 프레임**

아래 링크 사이트의 경우 x86 어셈을 가지고 설명하고 있습니다.\\
제 기준에서 내용이 다소 어렵게 느껴졌지만 전체적인 그림은 이해할 수 있었습니다.\\
교재 95p에서 나오는 r5, r6가 x86 어셈에서는 r5 = ebp, r6 = esp를 말하는 것 같습니다.\\

[[ http://www.tipssoft.com/bulletin/board.php?bo_table=FAQ&wr_id=618 | 스택 1]] \\
[[ http://www.tipssoft.com/bulletin/board.php?bo_table=FAQ&wr_id=619 | 스택 2]] \\

** 2,3주차 스터디 내용 **

2,3주차 스터디 한 내용을 복습하면서 책의 내용을 정리해보았습니다.
4,5주차는 너무 바빠 못 만들었습니다.

내용 :
  1. chapter 1. UNIX V6의 전체 큰그림
  2. chapter 2. 프로세스
  
[[ http://www.slideshare.net/yeswldms/20150502-2-unix-v6 | 2주차 1]] \\
[[ http://www.slideshare.net/yeswldms/20150502-2-unix-v6-2 | 2주차 2]] \\
[[ http://www.slideshare.net/yeswldms/20150509-2-3-unix-v6 | 2주차 3 (구조체)]] \\
[[ http://www.slideshare.net/yeswldms/20150509-2-3-unix-v6-48235861?related=1 | 3주차 1]] \\

