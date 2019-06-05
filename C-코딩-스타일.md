# C 
## C 시큐어 코딩 가이드 (행정안전부)
* [C 시큐어 코딩 가이드 (행정 안전부)](https://www.mois.go.kr/cmm/fms/FileDown.do?atchFileId=FILE_000000000046959&fileSn=1)
## CERT C 시큐어 코딩 표준
<div class="content-wrapper">
      <p><a href="https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard" class="external-link" rel="nofollow">https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard</a></p>
      <h2 id="id-[실외무인경비로봇]4.코딩규칙-Rules"><span style="color: rgb(0,0,0);">Rules</span></h2>
      <ul class="content-by-label">
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1064">Rule 01. Preprocessor (PRE)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=331" rel="nofollow" class="external-link">Rule 02. Declarations and Initialization (DCL)</a></p></li>
       <li><p><a rel="nofollow" class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=358">Rule 03. Expressions (EXP)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=270" rel="nofollow" class="external-link">Rule 04. Integers (INT)</a></p></li>
       <li><p><a rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=372" class="external-link">Rule 05. Floating Point (FLP)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=263">Rule 06. Arrays (ARR)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=271" rel="nofollow">Rule 07: Characters and Strings (STR)</a></p></li>
       <li><p><a rel="nofollow" class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=437">Rule 08. Memory Management (MEM)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1040">Rule 09. Input Output (FIO)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=4317" rel="nofollow" class="external-link">Rule 10. Environment (ENV)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=3903" rel="nofollow">Rule 11. Signals (SIG)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=6619150" rel="nofollow" class="external-link">Rule 12. Error Handling (ERR)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=25034824" rel="nofollow" class="external-link">Rule 13. Application Programming Interfaces (API)</a></p></li>
       <li><p><a rel="nofollow" class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=46498126">Rule 14. Concurrency (CON)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=89948236" class="external-link" rel="nofollow">Rule 15. Concurrency [POSIX] (CONP)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=362">Rule 48. Miscellaneous (MSC)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1336" rel="nofollow">Rule 50. POSIX (POS)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=115507234" class="external-link" rel="nofollow">Rule 51. Microsoft Windows (WIN)</a></p></li>
      </ul>
      <h2 id="id-[실외무인경비로봇]4.코딩규칙-Recommendations"><span style="color: rgb(0,0,0);">Recommendations</span></h2>
      <ul class="content-by-label">
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237185" class="external-link" rel="nofollow">Rec. 01. Preprocessor (PRE)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237194" rel="nofollow">Rec. 02. Declarations and Initialization (DCL)</a></p></li>
       <li><p><a rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237200" class="external-link">Rec. 03. Expressions (EXP)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237210" rel="nofollow">Rec. 04. Integers (INT)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237216" rel="nofollow" class="external-link">Rec. 05. Floating Point (FLP)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237223" class="external-link" rel="nofollow">Rec. 06. Arrays (ARR)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237228" rel="nofollow">Rec. 07. Characters and Strings (STR)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237235">Rec. 08. Memory Management (MEM)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237241" rel="nofollow">Rec. 09. Input Output (FIO)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237195" rel="nofollow">Rec. 10. Environment (ENV)</a></p></li>
       <li><p><a rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237201" class="external-link">Rec. 11. Signals (SIG)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237206" class="external-link" rel="nofollow">Rec. 12. Error Handling (ERR)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237213" rel="nofollow">Rec. 13. Application Programming Interfaces (API)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237219" class="external-link" rel="nofollow">Rec. 14. Concurrency (CON)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237225" rel="nofollow">Rec. 15. Concurrency [POSIX] (CONP)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237230" rel="nofollow">Rec. 48. Miscellaneous (MSC)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237236">Rec. 50. POSIX (POS)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=158237242" rel="nofollow" class="external-link">Rec. 51. Microsoft Windows (WIN)</a></p></li>
      </ul>
      <p><br></p>
      <p><span class="confluence-embedded-file-wrapper"><img class="confluence-embedded-image confluence-external-resource" src="http://image.kyobobook.co.kr/images/book/large/215/l9788960771215.jpg" data-image-src="http://image.kyobobook.co.kr/images/book/large/215/l9788960771215.jpg"></span></p>
     </div>

### 참고
* [시큐어 코딩 가이드 (C)  - 행정안전부](https://www.mois.go.kr/frt/bbs/type001/commonSelectBoardArticle.do%3Bjsessionid=fr7QaTyG2gK5o02XJnYETp3havIQ1MGLKMYdWaaEe5me9IOk932SIy2BbP1AM08Z.mopwas54_servlet_engine1?bbsId=BBSMSTR_000000000012&nttId=42152)