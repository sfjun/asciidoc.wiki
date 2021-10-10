ifdef::env-github[] 
:imagesdir: foo/ 
endif::[]

= 211010 asciidoc 요약
https://narusas.github.io/2018/03/21/Asciidoc-basic.html#images 참조사이트


== 내용
[%hardbreaks]
2.1. 문단 (Paragraphs): 빈줄로 구분
2.2. 줄바꿈(line break): 줄끝에 +, 문단앞[%hardbreaks]
2.3. 경고(Admonitions): NOTE:, TIP:, IMPORTANT:, CAUTION:, WARNING:


2.4. Text formating
*bold* & **char**acter**s**,_italic_ & __char__acter__s__,`monospace` & ``char``acter``s``, `*_monospace bold italic phrase_*` &
``**__char__**``acter``**__s__**``
2.5. 치환 방지: \, \*Stars* will appear as *Stars*, not as bold text.


2.6. 목록(List) : *,-, .제목(무공백), 목록구분: 빈줄 주석(//-) 빈줄
2.6.1. 순서목록: 숫자.(공백), 자동:(.공백) 시작, [lowerroman, start=5]으로 변경 가능
2.6.2. 이름목록(Labeled list): 구분자 공백 아이템(CPU:: The brain of the computer.), [horizontal] 설명이 옆으로, :: 갯수로 단계구분(Operating Systems::, Linux:::)
2.6.3. 복잡한 목록 내용: 목록이 문단 하나 이상은 문단/블록 전에 +,
매번 + 불편하다면 오픈 블럭(--,--)을 사용
--,include::shared-content.adoc[],--


2.7. 링크와 이미지: hide-uri-scheme:, search/link:https://ecosia.org[Ecosia], 문서내부로 링크 <<id 또는 섹션 제목>>  
2.7.1. 이미지: image::sunset.jpg[Sunset], [#img-sunset], .A mountain sunset, [link=http://ww], image::sunset.jpg[Sunset,300,200]


2.8.1. 문서 제목, =, Line 1:저자이름, 이메일 주소, Line 2: 리비전, 날자, 기타
2.8.2. 문서 속성(Document attributes)
속성정의, :appversion: 1.0.0, 문서내 {appversion}로 사용, :toc: (Table of Contents) 목차요약, :linkcss!: 해제(제목전)
:imagesdir: ./images, :iconsdir: ./icons, :stylesdir: ./styles, :scriptsdir: ./js
2.8.3. 섹션제목,==, 5레벨까지, 레벨을 뛰어넘기 할수 없습니다., 섹션에 번호를 붙이고 싶다면 setnums 속성을 문서에 줍니다.


2.9. Block: 
…​.: 입력한 그대로 문자열이 생성됩니다.
----: Source Code 블럭
|===: 표(Table) 블럭
--: 위치에 따라 적절한 블럭으로 동작. 단 passthrough, table 제외
2.9.1. 블럭 제목
블럭 위에 . 으로 시작하는 제목 (블럭: 문단, 목록, 다른 블럭)


2.10. 빌딩 블럭
2.11. 제한 블럭(Delimited block)
comment, ////, 출력되지 않을 설명을 기술하기 위해
exmple, ====, 예제나 경고를 표기하기 위한 블럭
literal, …​., 소스코드나 키보드 입력을 그대로 출력하기 위한 블럭
listing,source, ----, 소스코드나 키보드입력을 표현하기 위함
open,  —, 익명 블럭. 다른 블럭 역활을 수행할수 있음.
pass, raw 문자열을 처리하지 않게한다
quote,verse, __, 인용문
sidebar, ****, 문서 본문 옆
table, |===


2.12. Tables
[cols=2*,options=header], 단축표현: [%header,cols=2*]
|===, |Name, |Group
컬럼의 너비조절은 [cols="2,3,5"]
컬럼안에 asciidoc 컨텐츠를 추가 [cols="2,3,5a"]
CSV에서 표를 만들어 낼수 있습니다.
[%header,format=csv]
|===, Artist,Track,Genre
Baauer,Harlem Shake,Hip Hop
The Lumineers,Ho Hey,Folk Rock, |===
CSV 파일을 읽어 들일수도 있습니다.
[%header,format=csv], |===, include::tracks.csv[], |===


2.13. Source Code
[source,javascript,linenums] 블럭을 이용한 줄번호
상위폴더 이동 ../ruby/ri20min.rb[]
2.14. Replacement
=> (C)