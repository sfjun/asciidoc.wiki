= 아스키독 설치
:asciidoctor: https://docs.asciidoctor.org
:rubyinstaller: https://rubyinstaller.org/downloads
:rubygems: https://rubygems.org

== asciidoc
문서모델

== asciidoctor
asciidoc의 문서 모델을 html, docbook, 매뉴얼페이지, pdf, epub과 같은 출력 형식으로 변환하는 프로세스

=== 다운로드, 설치
윈도우는 rubyinstall로 설치권장, {asciidoctor}[설치안내]

rubyinstaller-devkit-3.0.2-x64.exe, 다운로드, {rubyinstaller}[rubyinstaller]
exe 실행 설치하면 command 창으로 이동

=== 설치확인
----
gem -v // 버전확인
ruby -v // 버전확인
----
-v 버전 체크용
3.2.22
ruby 3.0.2p107 (2021-07-07 revision 0db68f0233) [x64-mingw32]

=== asciidoctor 설치
----
gem install asciidoctor
----
IMPORTANT: 매우 중요.
안하면 인터넷이 연결 안되어 수동으로 설치 +
asciidoctor 다운로드{rubygems}[보석다운로드] +
사이트 접속해서 키워드 검색, 오른쪽 아래 다운로드 클릭

다운받은 gem을 ruby 폴더에 놓고 실행
----
C:\mypro\ruby>gem install asciidoctor
----
Successfully installed asciidoctor-2.0.16
Parsing documentation for asciidoctor-2.0.16
Done installing documentation for asciidoctor after 2 seconds
1 gem installed

=== 설치확인
----
asciidoctor -v
----
Asciidoctor 2.0.16 [https://asciidoctor.org]
Runtime Environment (ruby 3.0.2p107 (2021-07-07 revision 0db68f0233) [x64-mingw32]) (lc:CP949 fs:UTF-8 in:UTF-8 ex:UTF-8)

=== 나스카 회피
아래 문제 발생
C:\mypro\ruby>asciidoctor dd.adoc
asciidoctor: FAILED: C:/mypro/ruby/dd.adoc: Failed to load AsciiDoc document - source is either binary or contains invalid Unicode data
  Use --trace for backtrace

파일을 직접 생성하면 나스카 적용으로
cmd에서 파일을 생성하는 방법으로 회피

----
ctl+c // 생성할 내용 복사
copy con xx.adoc //  adoc 파일명 생성
ctl+p //  con을 통한 입력
ctl+z // 입력 출력 및 파일 생성
----

=== encoding 문제
내용중 한글로 인해 아래 에러 발생
C:\mypro\ruby>asciidoctor bb.adoc
invalid byte sequence in UTF-8
  Use --trace for backtrace

생성 문서 자체를 UTF-8로 인코딩처리(cmd에서)
----
C:\mypro\ruby>"C:\Ruby30-x64\msys64\usr\bin\iconv.exe" -f cp949 -t utf-8 ee.adoc > ff.adoc // 파일변환
C:\mypro\ruby>asciidoctor ff.adoc // html 생성
----
NOTE: 굿

PowerShell에서 작업시
----
PS C:\mypro\ruby> Get-Content .\ee.adoc | Set-Content -Encoding utf8 ee-utf8.adoc
PS C:\mypro\ruby> asciidoctor ee-utf8.adoc
----
NOTE: 굿


== 기타 셋팅 확인

ruby 인코팅 확인
----
C:\mypro\ruby>
ruby -e 'puts [Encoding.default_external,Encoding.default_internal,"".encoding,__ENCODING__] * ","'
ruby -e 'puts
----
UTF-8,,CP949,CP949

CMD, utf-8로 변경
----
chcp // 현재 Active Code
chcp 65001 // 변경
----
Active code page: 65001

아스키닥터의 버전을 확인하면 인코딩 타입이 나옴
----
asciidoctor -v
----
>
Asciidoctor 2.0.16 [https://asciidoctor.org]
Runtime Environment (ruby 3.0.2p107 (2021-07-07 revision 0db68f0233) [x64-mingw32]) (lc:UTF-8 fs:UTF-8 in:UTF-8 ex:UTF-8)

    