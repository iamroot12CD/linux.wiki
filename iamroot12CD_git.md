###  Git 사용법 (Github 사용법)
##  git 설치 및 기본 설정

```shell
   sudo apt-get install git gitk
   git config --global user.name "이름"
   git config --global user.email "이메일"
   git config --global core.editor "vim"
   git config --global diff.tool "vimdiff"
   git config --global merge.tool "vimdiff"
```

##  새로운 프로젝트 만들기
```shell
   git init
   git add 파일이름
   git commit
	-> 커밋 메시지 입력 후 :wq로 저장
```

##  프로젝트 github에 연결하여 올리기
   * github.com 접속하고, 계정을 만들어서 로그인을 한다.
   * [new repository] 메뉴를 통해 새로운 레퍼지토리를 만든다. (새로운 레퍼지토리의 주소 기억)

```shell
   git remote add origin "레퍼지토리 주소"
   git push -u origin master
```

   * 참고: 매번 ID, PW를 입력하는게 귀찮으면 ssh-keygen으로 ssh를 만든 이후, github setting에서 ssh를 등록하면 된다.
		 이 내용에 관해서는 구글 검색을 참조할 것.

##  남의 프로젝트에 내 커밋 올리기 (pull request)
   * 남의 프로젝트를 내 계정으로 fork 한다. (https://github.com/iamroot12CD/linux 에 접속하여, 상단에 fork 누를 것!!)

```shell
   git clone "주소"
```

   * 항상 최신으로 유지하기 위해 upstream 등록
```shell
   git remote add --track master upstream https://github.com/iamroot12CD/linux.git
```

   * 커밋전에 항상 해야 할 일
```shell
   git fetch upstream
   git merge upstream/master
   git push
```

   * 이후, 본인의 github 계정에 접속하여 pull request를 요청한다.

##  관련 URL
   * [Git의 기초](https://rogerdudler.github.io/git-guide/index.ko.html)
   * [좀 더 Git을 자세히 알고 싶으면](http://git-scm.com/book/ko/v2/Git의-기초-수정하고-저장소에-저장하기)
   * [남의프로젝트에 감놔라 배놔라하기](https://dogfeet.github.io/articles/2012/how-to-github.html)

###  vim 사용법
##  기본 설치
```shell
   sudo apt-get install vim vim-gtk exuberant-ctags cscope
```

##  주석 플러그인과 vimrc 설정하기
```shell
   git clone https://github.com/iamroot12CD/iamroot_utils.git
```

  * 기존에 설치하신분들도 재설치해주세요~ vimrc가 추가되었습니다!
  * 위 깃에 제가 사용하던 vimrc 파일을 추가 업로드 하였습니다.
   자세한 설명은 스터디때 짤막하게 드릴게요 (cscope, ctags 설정도 추가)

```shell
" .vimrc 파일

set tags+=$HOME/src/kernel/linux/tags    " 자신의 리눅스 소스에 맞게 수정
cs add $HOME/src/kernel/linux/cscope.out " 자신의 리눅스 소스에 맞게 수정

```

 * 단축키 목록
   * 함수나 변수 위에서 ctrl + ] : 함수, 변수 정의, 선언부로 이동
   * 함수나 변수 위에서 ctrl + t : 호출 복귀(ctrl + ] 반대 기능)
   * 함수나 변수 위에서  ,css   : Find this C Symbol
   * 함수나 변수 위에서  ,csc   : Find functions calling this function
   * 함수나 변수 위에서  ,csd   : Find functions called by this function
   * 함수나 변수 위에서  ,csg   : "Find this definition
   * F5 : 주석
   * F3 : 블럭지정(v, V) 후 클립보드 복사, F4 : 클립보드 붙여넣기 (vim-gtk 설치 필요)


##  관련 URL
  * [ctags, cscope 설치 및 설정](http://csl.skku.edu/uploads/SSE3044F12/vim_ctags_cscope.pdf)
  * [vi 단축키 모음](https://kldp.org/node/102947)
  * [github ssh key 등록](http://nararacds.tistory.com/45)

###  기타
  * 작성자 : [norux](https://github.com/norux) , [fehead](https://github.com/fehead)
