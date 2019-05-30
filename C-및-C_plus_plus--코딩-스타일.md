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

## CERT C++ 시큐어 코딩 표준
https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=88046682

<div class="content-wrapper">
      <p><a href="https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=88046682" class="external-link" rel="nofollow">https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=88046682</a></p>
      <h2 id="id-[실외무인경비로봇]4.코딩규칙-Rules.1"><span style="color: rgb(0,0,0);">Rules</span></h2>
      <ul class="content-by-label">
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440556" class="external-link" rel="nofollow">Rule 01. Declarations and Initialization (DCL)</a></p></li>
       <li><p><a rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440561" class="external-link">Rule 02. Expressions (EXP)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440565" rel="nofollow">Rule 03. Integers (INT)</a></p></li>
       <li><p><a rel="nofollow" class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440573">Rule 04. Containers (CTR)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440577" rel="nofollow">Rule 05. Characters and Strings (STR)</a></p></li>
       <li><p><a rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440581" class="external-link">Rule 06. Memory Management (MEM)</a></p></li>
       <li><p><a class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440585" rel="nofollow">Rule 07. Input Output (FIO)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440597">Rule 08. Exceptions and Error Handling (ERR)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440601">Rule 09. Object Oriented Programming (OOP)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=146440610" class="external-link" rel="nofollow">Rule 49. Miscellaneous (MSC)</a></p></li>
      </ul>
      <h2 id="id-[실외무인경비로봇]4.코딩규칙-Recommendations.1"><span style="color: rgb(0,0,0);">Recommendations</span></h2>
      <ul class="content-by-label">
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=2474" rel="nofollow" class="external-link">Rec. 01. Declarations and Initialization (DCL)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=975" class="external-link" rel="nofollow">Rec. 02. Expressions (EXP)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=2284">Rec. 03. Integers (INT)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1018">Rec. 04. Containers (CTR)</a></p></li>
       <li><p><a rel="nofollow" class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1076">Rec. 05. Characters and Strings (STR)</a></p></li>
       <li><p><a rel="nofollow" class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1226">Rec. 06. Memory Management (MEM)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=3575" class="external-link" rel="nofollow">Rec. 07. Input Output (FIO)</a></p></li>
       <li><p><a rel="nofollow" class="external-link" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1551">Rec. 08. Exceptions and Error Handling (ERR)</a></p></li>
       <li><p><a rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=2708" class="external-link">Rec. 09. Object Oriented Programming (OOP)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=2727" class="external-link" rel="nofollow">Rec. 10. Floating Point Arithmetic (FLP)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=46498212" rel="nofollow" class="external-link">Rec. 11. Concurrency (CON)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1823" class="external-link" rel="nofollow">Rec. 12. Environment (ENV)</a></p></li>
       <li><p><a href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1420" class="external-link" rel="nofollow">Rec. 13: Signals (SIG)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=3286">Rec. 14. Preprocessor (PRE)</a></p></li>
       <li><p><a class="external-link" rel="nofollow" href="https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=1904">Rec. 49. Miscellaneous (MSC)</a></p><p><br></p></li>
      </ul>
      <p><span class="confluence-embedded-file-wrapper"><img class="confluence-embedded-image confluence-external-resource" src="http://image.kyobobook.co.kr/images/book/large/548/l9788960776548.jpg" data-image-src="http://image.kyobobook.co.kr/images/book/large/548/l9788960776548.jpg"></span></p>
     </div>

# C++ 코딩 스타일

<table class="wrapped confluenceTable">
        <tbody>
         <tr>
          <td class="confluenceTd"><span>M-C-UNINIT_MEMORY</span></td>
          <td class="confluenceTd"><span><span style="color: rgb(255,0,0);">지역 변수</span> 선언 시 <span style="color: rgb(255,0,0);">초기화</span></span></td>
         </tr>
         <tr>
          <td class="confluenceTd"><span>M-C-FLOAT_EQUAL</span></td>
          <td class="confluenceTd"><p><span><span style="color: rgb(255,0,0);">부동소수점</span> 비교 시 <s><span style="color: rgb(255,0,0);">==, != 사용 금지</span></s></span></p>
           <ul style="list-style-type: square;">
            <li>올바른 방법 : if (isEqual(a, b, 0.0001/*tolerance*/))</li>
           </ul></td>
         </tr>
         <tr>
          <td class="confluenceTd"><span>M-C-MISSING_RETURN</span></td>
          <td class="confluenceTd">함수 return 시 값 반환</td>
         </tr>
         <tr>
          <td class="confluenceTd"><span>M-C-STR_INIT_LENGTH</span></td>
          <td class="confluenceTd"><p>문자 배열 크기 = <span>문자열의 길이 + 1 (null 문자 포함)</span></p></td>
         </tr>
         <tr>
          <td class="confluenceTd"><span>M-C-RETURN_LOCAL</span></td>
          <td class="confluenceTd">
           <div class="content-wrapper">
            <p><span style="color: rgb(255,0,0);"><s>로컬 객체</s></span>에 대한 <span style="color: rgb(255,0,0);"><s>참조 금지</s></span></p>
            <div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code">
             <div class="codeContent panelContent pdl"> 
              <div><div id="highlighter_340159" class="syntaxhighlighter sh-midnight nogutter  cpp"><div class="toolbar"><span></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="code"><div class="container" title="Hint: double-click to select code"><div class="line number1 index0 alt2"><code class="cpp color1 bold">int</code><code class="cpp plain">* returnLocal()</code></div><div class="line number2 index1 alt1"><code class="cpp plain">{</code></div><div class="line number3 index2 alt2"><code class="cpp spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="cpp color1 bold">int</code> <code class="cpp plain">a;</code></div><div class="line number4 index3 alt1"><code class="cpp spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="cpp plain">...</code></div><div class="line number5 index4 alt2"><code class="cpp spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="cpp keyword bold">return</code> <code class="cpp plain">&amp;a; </code><code class="cpp comments">// 이러면 안됩니다 !</code></div><div class="line number6 index5 alt1"><code class="cpp plain">}</code></div></div></td></tr></tbody></table></div></div> 
             </div>
            </div>
           </div></td>
         </tr>
        </tbody>
       </table>

<table class="wrapped confluenceTable">
       <tbody>
        <tr>
         <td class="confluenceTd"><span>M-CPP-UNINIT_MEMORY</span></td>
         <td class="confluenceTd"><span style="color: rgb(255,0,0);">지역 변수</span> 선언 시 <span style="color: rgb(255,0,0);">초기화</span></td>
        </tr>
        <tr>
         <td class="confluenceTd"><span>M-CPP-FLOAT_EQUAL</span></td>
         <td class="confluenceTd"><span style="color: rgb(255,0,0);">부동소수점</span><span> 비교 시 </span><s><span style="color: rgb(255,0,0);">==, != 사용 금지</span></s></td>
        </tr>
        <tr>
         <td class="confluenceTd"><span>M-CPP-MISSING_RETURN</span></td>
         <td class="confluenceTd">함수 return 시 값 반환</td>
        </tr>
        <tr>
         <td class="confluenceTd"><span>M-CPP-STR_INIT_LENGTH</span></td>
         <td class="confluenceTd"><p>문자 배열 크기 = 문자열의 길이 + 1 (null 문자 포함)</p></td>
        </tr>
        <tr>
         <td class="confluenceTd"><span>M-CPP-RETURN_LOCAL</span></td>
         <td class="confluenceTd"><span style="color: rgb(255,0,0);"><s>로컬 객체</s></span><span>에 대한 </span><span style="color: rgb(255,0,0);"><s>참조 금지</s></span></td>
        </tr>
        <tr>
         <td colspan="1" class="confluenceTd"><span>M-CPP-DEALLOC_PAIR</span></td>
         <td colspan="1" class="confluenceTd"><p>메모리 할당/해지 방법</p>
          <ul style="list-style-type: square;">
           <li><span style="color: rgb(255,0,0);">new</span>() / new - <span style="color: rgb(255,0,0);">delete</span>() / delete</li>
           <li>new[]() / new[] - delete[]() / delete []</li>
           <li><span style="color: rgb(255,0,0);">malloc</span>(), calloc(), realloc() - <span style="color: rgb(255,0,0);">free</span>()</li>
          </ul></td>
        </tr>
       </tbody>
      </table>


### 참고
* [시큐어 코딩 가이드 (C)  - 행정안전부](https://www.mois.go.kr/frt/bbs/type001/commonSelectBoardArticle.do%3Bjsessionid=fr7QaTyG2gK5o02XJnYETp3havIQ1MGLKMYdWaaEe5me9IOk932SIy2BbP1AM08Z.mopwas54_servlet_engine1?bbsId=BBSMSTR_000000000012&nttId=42152)
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)