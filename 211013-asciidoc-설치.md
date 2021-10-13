https://docs.asciidoctor.org/asciidoctor/latest/install/windows/

Asciidoctor는 무엇입니까?
Asciidoctor는 AsciiDoc을 문서 모델로 구문 분석하고 HTML 5 , DocBook 5 , 매뉴얼 페이지, PDF 및 EPUB 3 과 같은 출력 형식으로 변환하기 위한 빠른 오픈 소스, 텍스트 프로세서입니다 . Asciidoctor는 Ruby 프로그래밍 언어로 작성되었습니다.

문서의 이 영역에서 Asciidoctor를 언급할 때 특히 Asciidoctor 코어로 축약된 코어 Asciidoctor 프로세서를 언급하고 있습니다. Asciidoctor는 AsciiDoc 처리를 위한 런타임, 확장 및 도구를 제공하는 프로젝트 제품군의 이름이기도 하기 때문에 이 한정자를 추가합니다.

설치를 단순화하기 위해 Asciidoctor는 패키지되어 asciidoctor 라는 RubyGem 으로 RubyGems.org에 배포됩니다 . asciidoctor gem은 Ruby 패키징 도구(gem 또는 번들)를 사용하여 모든 주요 운영 체제에 설치할 수 있습니다. Asciidoctor는 또한 Docker 이미지, 수많은 Linux 배포용 패키지 및 macOS용 패키지(Homebrew 및 MacPorts를 통해)로 배포됩니다.

Asciidoctor는 MIT 라이선스 조건에 따라 사용할 수 있고 GitHub에서 호스팅되는 오픈 소스 소프트웨어 입니다.

Asciidoctor는 AsciiDoc 언어를 위한 레거시 Python 기반 프로세서인 AsciiDoc.py의 후속 제품입니다. AsciiDoc.py를 사용하는 경우 AsciiDoc.py에서 Migrate를 따라 Asciidoctor로 업그레이드하는 방법을 알아보세요.


윈도우 버전 중 루비 인스톨러 선택 후 설치

https://rubyinstaller.org/downloads/

rubyinstaller-devkit-3.0.2-1-x64.exe

다운로드 및 설치

c:// 아래 설치
2021-09-28  오전 09:03    <DIR>          Ruby30-x64


Which components shall be installed? If unsure press ENTER [1,3]

> sh -lc true
mkdir: `/dev/shm'의 허가를 바꿀 수 없습니다: Permission denied
mkdir: `/dev/mqueue'의 허가를 바꿀 수 없습니다: Permission denied
'C:\Windows\system32\drivers\etc\hosts' -> '/etc/hosts'
'C:\Windows\system32\drivers\etc\protocol' -> '/etc/protocols'
'C:\Windows\system32\drivers\etc\services' -> '/etc/services'
'C:\Windows\system32\drivers\etc\networks' -> '/etc/networks'
gpg: /etc/pacman.d/gnupg/trustdb.gpg: trustdb created
gpg: no ultimately trusted keys found
gpg: starting migration from earlier GnuPG versions
gpg: porting secret keys from '/etc/pacman.d/gnupg/secring.gpg' to gpg-agent
gpg: migration succeeded
==> Generating pacman master key. This may take some time.
gpg: Generating pacman keyring master key...
...
Install MSYS2 and MINGW development toolchain succeeded

   1 - MSYS2 base installation
   2 - MSYS2 system update (optional)
   3 - MSYS2 and MINGW development toolchain

Which components shall be installed? If unsure press ENTER []


Which components shall be installed? If unsure press ENTER [] 1

> sh -lc true
MSYS2 seems to be properly installed

   1 - MSYS2 base installation
   2 - MSYS2 system update (optional)
   3 - MSYS2 and MINGW development toolchain

Which components shall be installed? If unsure press ENTER [] 2

> sh -lc true
MSYS2 seems to be properly installed
Check msys2-keyring version:
 -> up-to-date
Remove catgets to avoid conflicts while update  ...
> pacman -Rdd catgets libcatgets --noconfirm

> pacman -Syu --needed --noconfirm
:: 꾸러미 데이터베이스 동기화 중...
 mingw32                                    1428.1 KiB   109 KiB/s 00:13 [#######################################] 100%
 mingw64                                    1435.4 KiB   100 KiB/s 00:14 [#######################################] 100%
 ucrt64                                     1571.0 KiB  93.3 KiB/s 00:17 [#######################################] 100%
 clang64                                    1424.9 KiB  90.1 KiB/s 00:16 [#######################################] 100%
 msys                                        383.4 KiB  43.7 KiB/s 00:09 [#######################################] 100%
:: Starting core system upgrade...
경고: terminate other MSYS2 programs before proceeding
의존성 해결 중...
꾸러미 충돌을 찾는 중...

꾸러미 (5) filesystem-2021.06-2  mintty-1~3.5.1-1  msys2-runtime-3.2.0-15  pacman-6.0.1-3  pacman-mirrors-20210902-1

총 다운로드 크기:       9.38 MiB
총 설치 크기:          45.57 MiB
알짜 업그레이드 크기:   0.21 MiB

:: 설치를 진행하시겠습니까? [Y/n]
:: 꾸러미 가져오는 중...
 filesystem-2021.06-2-x86_64                  86.2 KiB   109 KiB/s 00:01 [#######################################] 100%
 pacman-mirrors-20210902-1-any                 4.1 KiB  3.17 KiB/s 00:01 [#######################################] 100%
 mintty-1~3.5.1-1-x86_64                     780.3 KiB   116 KiB/s 00:07 [#######################################] 100%
 msys2-runtime-3.2.0-15-x86_64                 2.8 MiB   836 KiB/s 00:00 [###################################----]  91%
 pacman-6.0.1-3-x86_64                      1856.0 KiB   240 KiB/s 00:15 [############---------------------------]  33%
 Total (3/5)                                   5.5 MiB  1075 KiB/s 00:03 [######################-----------------]  58%

gpg: next trustdb check due at 2022-03-03
(26/39) 업그레이드 중 grep                                               [#######################################] 100%
(27/39) 업그레이드 중 libatomic_ops                                      [#######################################] 100%
(28/39) 업그레이드 중 mingw-w64-x86_64-binutils                          [#######################################] 100%
(29/39) 업그레이드 중 mingw-w64-x86_64-headers-git                       [#######################################] 100%
(30/39) 업그레이드 중 mingw-w64-x86_64-crt-git                           [#######################################] 100%
(31/39) 업그레이드 중 mingw-w64-x86_64-libmangle-git                     [#######################################] 100%
(32/39) 업그레이드 중 mingw-w64-x86_64-libwinpthread-git                 [#######################################] 100%
(33/39) 업그레이드 중 mingw-w64-x86_64-mpfr                              [#######################################] 100%
(34/39) 업그레이드 중 mingw-w64-x86_64-pkgconf                           [#######################################] 100%
(35/39) 업그레이드 중 mingw-w64-x86_64-tools-git                         [#######################################] 100%
(36/39) 업그레이드 중 mingw-w64-x86_64-winpthreads-git                   [#######################################] 100%
(37/39) 업그레이드 중 msys2-keyring                                      [#######################################] 100%
==> msys2.gpg에서 키 덧붙이는 중...
==> 키 모음에 있는 폐기된 키들을 비활성화하는 중...
  -> Disabled 1 keys.
==> 신뢰 데이터베이스 업그레이드 중...
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: depth: 0  valid:   1  signed:   6  trust: 0-, 0q, 0n, 0m, 0f, 1u
gpg: depth: 1  valid:   6  signed:   6  trust: 0-, 0q, 0n, 6m, 0f, 0u
gpg: depth: 2  valid:   6  signed:   0  trust: 6-, 0q, 0n, 0m, 0f, 0u
gpg: next trustdb check due at 2022-03-03
(38/39) 업그레이드 중 pkgconf                                            [#######################################] 100%
(39/39) 업그레이드 중 wget                                               [#######################################] 100%
:: 후처리 훅들을 실행 중...
(1/1) Updating the info directory file...
MSYS2 system update (optional) succeeded

   1 - MSYS2 base installation
   2 - MSYS2 system update (optional)
   3 - MSYS2 and MINGW development toolchain

Which components shall be installed? If unsure press ENTER []

> sh -lc true
MSYS2 seems to be properly installed
Install MSYS2 and MINGW development toolchain ...
> pacman -S --needed --noconfirm autoconf autogen automake-wrapper diffutils file gawk grep libtool m4 make patch sed texinfo texinfo-tex wget mingw-w64-x86_64-binutils mingw-w64-x86_64-crt-git mingw-w64-x86_64-gcc mingw-w64-x86_64-gcc-libs mingw-w64-x86_64-headers-git mingw-w64-x86_64-libmangle-git mingw-w64-x86_64-libwinpthread-git mingw-w64-x86_64-make mingw-w64-x86_64-tools-git mingw-w64-x86_64-winpthreads-git pkgconf mingw-w64-x86_64-pkgconf
경고: autoconf-2.71-1는 최신 버전입니다 -- 건너뜀
경고: autogen-5.18.16-1는 최신 버전입니다 -- 건너뜀
경고: automake-wrapper-11-1는 최신 버전입니다 -- 건너뜀
경고: diffutils-3.8-1는 최신 버전입니다 -- 건너뜀
경고: file-5.40-2는 최신 버전입니다 -- 건너뜀
경고: gawk-5.1.0-1는 최신 버전입니다 -- 건너뜀
경고: grep-3.6-1는 최신 버전입니다 -- 건너뜀
경고: libtool-2.4.6-11는 최신 버전입니다 -- 건너뜀
경고: m4-1.4.19-1는 최신 버전입니다 -- 건너뜀
경고: make-4.3-1는 최신 버전입니다 -- 건너뜀
경고: patch-2.7.6-1는 최신 버전입니다 -- 건너뜀
경고: sed-4.8-1는 최신 버전입니다 -- 건너뜀
경고: texinfo-6.8-1는 최신 버전입니다 -- 건너뜀
경고: texinfo-tex-6.8-1는 최신 버전입니다 -- 건너뜀
경고: wget-1.21.2-1는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-binutils-2.37-4는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-crt-git-9.0.0.6294.f5ac9206e-1는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-gcc-10.3.0-5는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-gcc-libs-10.3.0-5는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-headers-git-9.0.0.6294.f5ac9206e-1는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-libmangle-git-9.0.0.6294.f5ac9206e-1는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-libwinpthread-git-9.0.0.6294.f5ac9206e-1는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-make-4.3-1는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-tools-git-9.0.0.6294.f5ac9206e-1는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-winpthreads-git-9.0.0.6294.f5ac9206e-1는 최신 버전입니다 -- 건너뜀
경고: pkgconf-1.8.0-1는 최신 버전입니다 -- 건너뜀
경고: mingw-w64-x86_64-pkgconf-1.8.0-2는 최신 버전입니다 -- 건너뜀
 할 일이 없습니다
Install MSYS2 and MINGW development toolchain succeeded

   1 - MSYS2 base installation
   2 - MSYS2 system update (optional)
   3 - MSYS2 and MINGW development toolchain

Which components shall be installed? If unsure press ENTER []

Ruby 패키징을 사용하여 설치
RVM을 사용하여 Ruby를 설치하고 를 사용하여 활성화했으면 rvm use 3.0터미널을 열고 다음을 입력합니다.

>
C:\Users\삼성화재>gem install asciidoctor
>>
Fetching asciidoctor-2.0.16.gem
Successfully installed asciidoctor-2.0.16
Parsing documentation for asciidoctor-2.0.16
Installing ri documentation for asciidoctor-2.0.16
Done installing documentation for asciidoctor after 4 seconds
1 gem installed


gem이 성공적으로 설치되면 Asciidoctor의 명령줄 인터페이스(CLI) 를 PATH에서 사용할 수 있습니다. Asciidoctor를 사용할 수 있는지 확인하려면 다음을 실행하십시오.
버전확인
>
asciidoctor --version

>>
Asciidoctor 2.0.16 [https://asciidoctor.org]
Runtime Environment (ruby 3.0.2p107 (2021-07-07 revision 0db68f0233) [x64-mingw32]) (lc:CP949 fs:UTF-8 in:UTF-8 ex:UTF-8)


gem update명령을 사용하여 Asciidoctor를 업그레이드할 수 있습니다 .
>
gem update asciidoctor

처번째 파일 생성
-----------------------------------------------------------
my-document.adoc 파일생성, 
>
C:\mypro\ruby>asciidoctor my-document.adoc

>>

C:\mypro\ruby>


>
C:\mypro\ruby>dir

>>
C 드라이브의 볼륨에는 이름이 없습니다.
 볼륨 일련 번호: E86B-1160

 C:\mypro\ruby 디렉터리

2021-09-28  오전 10:04    <DIR>          .
2021-09-28  오전 10:04    <DIR>          ..
2021-09-28  오전 10:02               300 my-document.adoc
2021-09-28  오전 10:04            30,635 my-document.html
               2개 파일              30,935 바이트
               2개 디렉터리  133,118,836,736 바이트 남음

C:\mypro\ruby>


-----------------------------------
VSC 에서

Visual Studio Code는 AsciiDoc에 대한 풍부한 언어 지원과 입력 시 실시간 미리 보기를 제공합니다.

Visual Studio 코드를 설치합니다 .

Visual Studio Code를 시작하고 Ctrl+P 를 눌러 빠른 열기 대화 상자를 엽니다 .

다음 명령을 입력하여 AsciiDoc 확장(João Pinto 작성)을 찾아 설치합니다.
ext install asciidoctor.asciidoctor-vscode


측면으로 미리보기 열기 - ctrl+k v(Mac: cmd+k v)



PDF로 내보내기
확장 프로그램은 AsciiDoc 파일을 PDF로 내보내는 빠른 명령을 제공합니다.

명령 팔레트 열기 - ctrl+shift+p또는 F1(Mac: cmd+shift+p)
AsciiDoc 선택 : 문서를 PDF로 내보내기
생성된 PDF의 폴더 및 파일 이름 선택
기본적으로 별도의 바이너리가 다운로드되어 문서를 PDF 형식으로 렌더링하는 데 사용됩니다. Asciidoctor PDF를 사용하려면 옵션 asciidoc.use_asciidoctorpdf을 true.
( 옵션에서 자세한 내용을 참조하십시오 )

HTML로 저장
확장 기능은 기본 Asciidoctor 스타일시트를 사용하여 AsciiDoc 파일을 HTML로 내보내는 빠른 명령을 제공합니다.

명령 팔레트 열기 - ctrl+shift+p또는 F1(Mac: cmd+shift+p)
AsciiDoc 선택 : HTML 문서 저장
파일은 원본 문서와 동일한 폴더에 생성됩니다.
ctrl+alt+s(Mac: cmd+alt+s)의 단축키 도 문서를 저장합니다.

문서북에 저장
확장 프로그램은 AsciiDoc 파일을 Docbook으로 내보내는 빠른 명령을 제공합니다.

명령 팔레트 열기 - ctrl+shift+p또는 F1(Mac: cmd+shift+p)
AsciiDoc 선택 : Docbook에 저장
파일은 원본 문서와 동일한 폴더에 생성됩니다.

vsc
>
gem install rouge
>>
Fetching rouge-3.26.1.gem
Successfully installed rouge-3.26.1
Parsing documentation for rouge-3.26.1
Installing ri documentation for rouge-3.26.1
Done installing documentation for rouge after 9 seconds



PS C:\mypro\ruby> gem install coderay
Fetching coderay-1.1.3.gem
Successfully installed coderay-1.1.3
invalid options: -SNw2
(invalid options are ignored)
Parsing documentation for coderay-1.1.3
Installing ri documentation for coderay-1.1.3
Done installing documentation for coderay after 2 seconds
1 gem installed
PS C:\mypro\ruby>


주의
영어가 아닌 Windows 환경을 사용하는 Encoding::UndefinedConversionError경우 Asciidoctor를 호출할 때 충돌할 수 있습니다 . 이 문제를 해결하려면 콘솔의 활성 코드 페이지를 UTF-8로 변경하는 것이 좋습니다.

chcp 65001

이렇게 변경하면 모든 유니코드 골칫거리가 사라집니다. Eclipse와 같은 IDE를 사용하는 경우 인코딩도 UTF-8로 설정해야 합니다. Asciidoctor는 모든 곳에서 UTF-8을 사용할 때 가장 잘 작동합니다.


DocGist는 Gists( http://gist.github.com ), GitHub 저장소, Dropbox 폴더 및 기타 소스 에서 가져온 AsciiDoc 문서 를 HTML 로 변환하는 URL 프록시 도구입니다 . HTML로의 변환은 Asciidoctor.js JavaScript 라이브러리를 사용하여 브라우저(클라이언트 측)에서 수행됩니다 . DocGist는 호스트가 도메인 간 액세스를 허용하는 한 어디에나 있는 문서를 렌더링할 수 있습니다.


PS C:\mypro\ruby> gem install asciidoctor-diagram
Fetching asciidoctor-diagram-plantuml-1.2021.8.gem
Fetching asciidoctor-diagram-2.2.1.gem
Fetching asciidoctor-diagram-ditaamini-1.0.1.gem
Successfully installed asciidoctor-diagram-plantuml-1.2021.8
Successfully installed asciidoctor-diagram-ditaamini-1.0.1
Successfully installed asciidoctor-diagram-2.2.1
Parsing documentation for asciidoctor-diagram-plantuml-1.2021.8
Installing ri documentation for asciidoctor-diagram-plantuml-1.2021.8
Parsing documentation for asciidoctor-diagram-ditaamini-1.0.1
Installing ri documentation for asciidoctor-diagram-ditaamini-1.0.1
Parsing documentation for asciidoctor-diagram-2.2.1
Installing ri documentation for asciidoctor-diagram-2.2.1
Done installing documentation for asciidoctor-diagram-plantuml, asciidoctor-diagram-ditaamini, asciidoctor-diagram after 2 seconds
3 gems installed
PS C:\mypro\ruby>


sample.adoc
[plantuml, target=diagram-classes, format=png]   
....
class BlockProcessor
class DiagramBlock
class DitaaBlock
class PlantUmlBlock

BlockProcessor <|-- DiagramBlock
DiagramBlock <|-- DitaaBlock
DiagramBlock <|-- PlantUmlBlock

터미널에서 다이어그램 생성
-r플래그를 사용하여 터미널에서 Asciidoctor 다이어그램을 로드할 수 있습니다 .

>
asciidoctor -r asciidoctor-diagram sample.adoc

>>
png 파일 생성, 탐색기로 확인

================================
asciidoc neo4j 

https://github.com/neo4j-contrib/neo4j-asciidoctor-extensions

이 저장소에는 AsciiDoc 콘텐츠를 처리하고 게시하기 위해 Neo4j 에서 만든 Asciidoctor 확장이 포함되어 있습니다.
================================

PS C:\mypro\ruby> gem install neo4j-asciidoctor-extensions
ERROR:  While executing gem ... (NoMethodError)
    undefined method `request' for nil:NilClass
PS C:\mypro\ruby>


foreach 구문 실행
-----------------------------------------
CREATE (y:Year {year: 2014})
FOREACH (m in range(1,12) |
   MERGE (y)-[:HAS_MONTH]->(:Month {month:m})
)

-----------------------------------------
webserver 가동 키

C:\mypro\ruby>ruby -run -e httpd . -p 5000 -b 127.0.0.1
webrick is not found. You may need to `gem install webrick` to install webrick.

C:\mypro\ruby>gem install webrick
Fetching webrick-1.7.0.gem
Successfully installed webrick-1.7.0
Parsing documentation for webrick-1.7.0
Installing ri documentation for webrick-1.7.0
Done installing documentation for webrick after 2 seconds
1 gem installed

C:\mypro\ruby>ruby -run -e httpd . -p 5000 -b 127.0.0.1
[2021-09-29 08:58:08] INFO  WEBrick 1.7.0
[2021-09-29 08:58:08] INFO  ruby 3.0.2 (2021-07-07) [x64-mingw32]
[2021-09-29 08:58:08] INFO  WEBrick::HTTPServer#start: pid=27056 port=5000
----

C:\mypro\ruby>gem install neo4j-ruby-driver
Fetching tzinfo-2.0.4.gem
Fetching neo4j-ruby-driver-1.7.5.gem
Fetching recursive-open-struct-1.1.3.gem
Fetching zeitwerk-2.4.2.gem
Fetching ffi-1.15.4-x64-mingw32.gem
Fetching activesupport-6.1.4.1.gem
Successfully installed zeitwerk-2.4.2
Successfully installed recursive-open-struct-1.1.3
Successfully installed ffi-1.15.4-x64-mingw32
Successfully installed tzinfo-2.0.4
Successfully installed activesupport-6.1.4.1
Successfully installed neo4j-ruby-driver-1.7.5
Parsing documentation for zeitwerk-2.4.2
Installing ri documentation for zeitwerk-2.4.2
Parsing documentation for recursive-open-struct-1.1.3
Installing ri documentation for recursive-open-struct-1.1.3
Parsing documentation for ffi-1.15.4-x64-mingw32
Installing ri documentation for ffi-1.15.4-x64-mingw32
Parsing documentation for tzinfo-2.0.4
Installing ri documentation for tzinfo-2.0.4
Parsing documentation for activesupport-6.1.4.1
Installing ri documentation for activesupport-6.1.4.1
Parsing documentation for neo4j-ruby-driver-1.7.5
Installing ri documentation for neo4j-ruby-driver-1.7.5
Done installing documentation for zeitwerk, recursive-open-struct, ffi, tzinfo, activesupport, neo4j-ruby-driver after 18 seconds
6 gems installed

C:\mypro\ruby>

$ gem install neo4j-java-driver
에러


https://bitlog.tistory.com/58