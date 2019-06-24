# C++ 코딩 스타일
* doxygen 으로 API 문서 자동화

<div class="table-wrap"><table class="wrapped confluenceTable"><colgroup><col><col><col><col></colgroup><tbody><tr><th colspan="3" class="confluenceTh"><br></th><th colspan="1" class="confluenceTh">예제</th></tr><tr><th colspan="2" class="confluenceTh">언어 버전</th><td class="confluenceTd"><span>C+11</span></td><td colspan="1" class="confluenceTd"><br></td></tr><tr><th colspan="2" class="confluenceTh">일반 명명 규칙</th><td class="confluenceTd"><p><s>약어보다는</s> 이해할 수 있는 이름 사용</p><p>Camel Case</p></td><td colspan="1" class="confluenceTd"><p><s>int n;</s><span> </span><img class="emoticon emoticon-question" src="/main/s/en_GB/7201/e9483755159fbecaf5aef9b1eebd094ee4430d2f/_/images/icons/emoticons/help_16.png" data-emoticon-name="question" alt="(question)"><span> → int price_count_reader;</span></p><p><span><s>StartRPC()</s><span> → StartRpc()</span><br></span></p></td></tr><tr><th colspan="2" class="confluenceTh">파일명</th><td colspan="1" class="confluenceTd"><p>소문자</p><p>단어간 구분자 '_'</p><p>확장자 - <s>.cc</s> .cpp, .h<s>pp</s></p></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><p><span>my_useful_class.cc</span></p><p><span><br></span></p><p><span>API 작성 양식</span></p><div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl">
<div><div id="highlighter_471487" class="syntaxhighlighter sh-default nogutter  cpp"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="code"><div class="container" title="Hint: double-click to select code"><div class="line number1 index0 alt2"><code class="cpp comments">/**</code></div><div class="line number2 index1 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @file&nbsp;&nbsp;&nbsp; CSLAMService.hpp</code></div><div class="line number3 index2 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @brief&nbsp;&nbsp; (클래스) 파일에 대한 1~2줄로 설명</code></div><div class="line number4 index3 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @details 첫문장&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : 정의.&lt;p&gt;</code></div><div class="line number5 index4 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2번째 문장&nbsp; : 구체적인 설명</code></div><div class="line number6 index5 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @author&nbsp; 개발자(이메일주소@lge.com)</code></div><div class="line number7 index6 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @date&nbsp;&nbsp;&nbsp; 2018-10-30</code></div><div class="line number8 index7 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @version 0.0.1</code></div><div class="line number9 index8 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @warning Copyright(C) 2016 LG Electronics Co., LTD., Seoul, Korea</code></div><div class="line number10 index9 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; All Rights are Reserved.</code></div><div class="line number11 index10 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">*/</code></div><div class="line number12 index11 alt1">&nbsp;</div><div class="line number13 index12 alt2"><code class="cpp preprocessor">##########################################################################################################</code></div><div class="line number14 index13 alt1"><code class="cpp preprocessor"># include</code></div><div class="line number15 index14 alt2"><code class="cpp preprocessor">##########################################################################################################</code></div><div class="line number16 index15 alt1">&nbsp;</div><div class="line number17 index16 alt2"><code class="cpp preprocessor">#include "base/Debug.h"</code></div><div class="line number18 index17 alt1"><code class="cpp preprocessor">#include "common/CRPMath.h"</code></div><div class="line number19 index18 alt2">&nbsp;</div><div class="line number20 index19 alt1"><code class="cpp preprocessor">##########################################################################################################</code></div><div class="line number21 index20 alt2"><code class="cpp preprocessor"># define</code></div><div class="line number22 index21 alt1"><code class="cpp preprocessor">##########################################################################################################</code></div><div class="line number23 index22 alt2">&nbsp;</div><div class="line number24 index23 alt1"><code class="cpp preprocessor">#define SLAM_MAP_DATAPATH&nbsp;&nbsp; ("./map/")</code></div><div class="line number25 index24 alt2">&nbsp;</div><div class="line number26 index25 alt1"><code class="cpp preprocessor">##########################################################################################################</code></div><div class="line number27 index26 alt2"><code class="cpp preprocessor"># namespace</code></div><div class="line number28 index27 alt1"><code class="cpp preprocessor">##########################################################################################################</code></div><div class="line number29 index28 alt2">&nbsp;</div><div class="line number30 index29 alt1"><code class="cpp keyword bold">using</code> <code class="cpp keyword bold">namespace</code> <code class="cpp plain">VSLAM;</code></div><div class="line number31 index30 alt2"><code class="cpp keyword bold">using</code> <code class="cpp keyword bold">namespace</code> <code class="cpp plain">std;</code></div><div class="line number32 index31 alt1">&nbsp;</div><div class="line number33 index32 alt2"><code class="cpp preprocessor">##########################################################################################################</code></div><div class="line number34 index33 alt1"><code class="cpp preprocessor"># class</code></div><div class="line number35 index34 alt2"><code class="cpp preprocessor">##########################################################################################################</code></div><div class="line number36 index35 alt1">&nbsp;</div><div class="line number37 index36 alt2"><code class="cpp comments">/**</code></div><div class="line number38 index37 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @class&nbsp;&nbsp; CSLAMService</code></div><div class="line number39 index38 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @brief&nbsp;&nbsp; 간략한 설명</code></div><div class="line number40 index39 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @details&nbsp;&nbsp;&nbsp;&nbsp; 자세한 설명</code></div><div class="line number41 index40 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @see&nbsp;&nbsp;&nbsp;&nbsp; 참조하면 도움이 되는 함수, 파일, 구조체 등</code></div><div class="line number42 index41 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @since&nbsp;&nbsp; 1.0</code></div><div class="line number43 index42 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @todo&nbsp;&nbsp;&nbsp; 추가 작업해야 하는 사항</code></div><div class="line number44 index43 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">*</code></div><div class="line number45 index44 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">*/</code></div><div class="line number46 index45 alt1"><code class="cpp keyword bold">class</code> <code class="cpp plain">CSLAMService : </code><code class="cpp keyword bold">public</code> <code class="cpp plain">AService, </code><code class="cpp keyword bold">public</code> <code class="cpp plain">VSLAM::INotify</code></div><div class="line number47 index46 alt2"><code class="cpp plain">{</code></div><div class="line number48 index47 alt1"><code class="cpp keyword bold">public</code><code class="cpp plain">:</code></div><div class="line number49 index48 alt2">&nbsp;</div><div class="line number50 index49 alt1"><code class="cpp comments">/**</code></div><div class="line number51 index50 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @brief&nbsp;&nbsp; 간략한 설명</code></div><div class="line number52 index51 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @details&nbsp;&nbsp;&nbsp;&nbsp; 자세한 설명</code></div><div class="line number53 index52 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @param&nbsp;&nbsp; RPNavi::NaviPos2D oInitPos 로봇의 초기 위치 정보&nbsp;&nbsp;&nbsp;&nbsp; &lt;- 입력</code></div><div class="line number54 index53 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @param&nbsp;&nbsp; ...</code></div><div class="line number55 index54 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @return&nbsp; void&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;- 출력</code></div><div class="line number56 index55 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @throws&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (옵션 C++ &lt;- 오동작시 대응 방법)</code></div><div class="line number57 index56 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @see&nbsp;&nbsp;&nbsp;&nbsp; 참조하면 도움이 되는 함수, 파일, 구조체 등</code></div><div class="line number58 index57 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @since&nbsp;&nbsp; 1.0</code></div><div class="line number59 index58 alt2"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">* @todo&nbsp;&nbsp;&nbsp; 추가 작업해야 하는 사항</code></div><div class="line number60 index59 alt1"><code class="cpp spaces">&nbsp;</code><code class="cpp comments">*/</code></div><div class="line number61 index60 alt2"><code class="cpp spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="cpp keyword bold">void</code> <code class="cpp plain">setRobotInitPos(RPNavi::NaviPos2D oInitPos);</code></div><div class="line number62 index61 alt1">&nbsp;</div><div class="line number63 index62 alt2">&nbsp;</div><div class="line number64 index63 alt1">&nbsp;</div><div class="line number65 index64 alt2"><code class="cpp keyword bold">protected</code><code class="cpp plain">:</code></div><div class="line number66 index65 alt1"><code class="cpp spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="cpp comments">// </code></div><div class="line number67 index66 alt2"><code class="cpp keyword bold">private</code><code class="cpp plain">:</code></div><div class="line number68 index67 alt1"><code class="cpp spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="cpp comments">// </code></div><div class="line number69 index68 alt2"><code class="cpp plain">}</code></div></div></td></tr></tbody></table></div></div>
</div></div><p><span><br></span></p></div></td></tr><tr><th colspan="2" class="confluenceTh">namespace명</th><td colspan="1" class="confluenceTd"><p>소문자</p><p>디렉토리명과 일치</p><p>최상위 namespace명 - 프로젝트명</p></td><td colspan="1" class="confluenceTd">websearch::index::frobber_internal</td></tr><tr><th colspan="2" class="confluenceTh">macro명</th><td colspan="1" class="confluenceTd"><p>대문자</p><p>단어간 구분자 '_'</p></td><td colspan="1" class="confluenceTd"><pre>#define PI_ROUNDED 3.0</pre></td></tr><tr><th colspan="2" class="confluenceTh">타입명<br>(클래스명 ...)</th><td colspan="1" class="confluenceTd"><p>대문자로 시작 - 이후 소문자</p><p>단어간 구분자 - Camel Case</p></td><td colspan="1" class="confluenceTd">class UrlTable {...</td></tr><tr><th colspan="2" class="confluenceTh">enumerator명</th><td colspan="1" class="confluenceTd"><p>대문자로 시작</p><p>단어간 구분자 - Camel Case</p></td><td colspan="1" class="confluenceTd"><pre>enum UrlTableErrors {
  kOK = 0,
  kErrorOutOfMemory,
  kErrorMalformedInput,
};</pre></td></tr><tr><th colspan="2" class="confluenceTh">함수명</th><td colspan="1" class="confluenceTd"><p>대문자로 시작</p><p>단어간 구분자 - Camel Case</p></td><td colspan="1" class="confluenceTd"><pre>AddTableEntry()</pre></td></tr><tr><th colspan="2" class="confluenceTh">상수명</th><td colspan="1" class="confluenceTd"><p>k로 시작</p><p>단어간 구분자 - Camel Case</p></td><td colspan="1" class="confluenceTd"><pre>const int kAndroid8_0_0 = 24;</pre></td></tr><tr><th rowspan="3" class="confluenceTh">변수명</th><th colspan="1" class="confluenceTh">일반 변수</th><td colspan="1" class="confluenceTd"><p>소문자</p><p>단어간 구분자 '_'</p></td><td colspan="1" class="confluenceTd">string table_name;</td></tr><tr><th colspan="1" class="confluenceTh"><span>구조체 데이터 멤버</span></th><td colspan="1" class="confluenceTd"><p>소문자</p><p>단어간 구분자 '_'</p></td><td colspan="1" class="confluenceTd"><pre>struct UrlTableProperties {
  int num_entries;
  static Pool&lt;UrlTableProperties&gt;* pool;
};</pre></td></tr><tr><th colspan="1" class="confluenceTh">클래스 데이터 멤버</th><td colspan="1" class="confluenceTd"><p>소문자</p><p>단어간 구분자 '_'</p><p>맨 끝 '_'</p></td><td colspan="1" class="confluenceTd"><pre>class TableInfo {
  ...
 private:
  string table_name_;
  static Pool&lt;TableInfo&gt;* pool_;
};</pre></td></tr></tbody></table></div>

# CERT C++ 시큐어 코딩 표준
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
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)