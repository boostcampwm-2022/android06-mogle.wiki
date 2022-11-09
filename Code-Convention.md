<html>
<body>
<!--StartFragment--><h1>1. Kotlin</h1>
<h3>패키지</h3>
<ul>
<li>패키지명은 항상 소문자</li>
</ul>
<h3>함수명</h3>
<ul>
<li>ViewModel을 <code>observe()</code> 할 때 모아놓는 함수 이름</li>
</ul>
<pre><code class="language-kotlin">fun setupXXX()
</code></pre>
<ul>
<li>서버에서 데이터를 불러올 때 함수 (<code>return</code> 값 없는 경우)</li>
</ul>
<pre><code class="language-kotlin">fun fetchXXX()
</code></pre>
<ul>
<li>서버에 저장할 때 함수</li>
</ul>
<pre><code class="language-kotlin">fun saveXXX()
</code></pre>
<ul>
<li><code>return</code> 값이 있는 데이터를 불러올 때 함수</li>
</ul>
<pre><code class="language-kotlin">fun getXXX()
</code></pre>
<ul>
<li>복수형을 가져올 땐 뒤에 <code>s</code> 붙이기</li>
</ul>
<pre><code class="language-kotlin">fun getProducts()
</code></pre>
<ul>
<li>BindingAdpater 함수는 <code>bindXXX</code> 형태로 정의</li>
</ul>
<pre><code class="language-kotlin">fun bindIsGone(view: View, isGone: Boolean)
</code></pre>
<h1>2. Resource</h1>
<h2>Layout</h2>
<ul>
<li><code>&lt;WHAT&gt;_&lt;WHERE&gt;</code></li>
</ul>
<h3>&lt;WHAT&gt;</h3>


Prefix | 설명
-- | --
activity_ | Activity에 쓰이는 layout
fragment_ | Fragment에 쓰이는 layout
dialog_ | Dialog에서 쓰이는 layout
view_ | CustomView에서 쓰이는 layout
list_item_ | RecyclerView, GridView, ListView 등에서 ViewHolder에 쓰이는 layout
layout_ | <include/> 로 재사용되는 공통의 layout



<h2>String</h2>
<ul>
<li><code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;</code></li>
<li>다양한 화면에서 사용되는 텍스트라면 <code>all_&lt;DESCRIPTION&gt;</code>
<ul>
<li>ex) <code>all_yes</code> : 네</li>
<li>ex) <code>permission_dialog_camera_description</code>: 카메라권한을 요구하는 Dialog의 설명내용</li>
</ul>
</li>
</ul>
<h1>3. Class</h1>
<h3>UseCase</h3>
<ul>
<li>List를 가져오는 경우 UseCase의 이름은 <code>GetXXXListUseCase</code> 로 정의
<ul>
<li><code>s</code> 로 표현하게 되면 단수를 가져오는 클래스와 헷갈리기 때문</li>
</ul>
</li>
</ul>
<!--EndFragment-->
</body>
</html>