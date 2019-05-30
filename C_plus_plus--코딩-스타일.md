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

### 참고
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)