<html>
<body>
<div class="details">
<ul class="blockList">
<li class="blockList">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<ul class="blockList">
<li class="blockList"><a name="constructor.detail">
<!--   -->
</a>
<h3>Constructor Detail</h3>
<a name="HelpDialog-javax.swing.JFrame-java.lang.Object:A:A-java.lang.Object:A-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>HelpDialog</h4>
<pre>public&nbsp;HelpDialog(javax.swing.JFrame&nbsp;frame,
                  java.lang.Object[][]&nbsp;data,
                  java.lang.Object[]&nbsp;headings)</pre>
<div class="block">Generates Help Dialog. Use this if you have raw Data</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>frame</code> - pass the instance of frame</dd>
<dd><code>data</code> - data of the table</dd>
<dd><code>headings</code> - headings of the table</dd>
</dl>
</li>
</ul>
<a name="HelpDialog-javax.swing.JFrame-java.lang.String-java.lang.String-int-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>HelpDialog</h4>
<pre>public&nbsp;HelpDialog(javax.swing.JFrame&nbsp;frame,
                  java.lang.String&nbsp;columns,
                  java.lang.String&nbsp;appendQuery,
                  int&nbsp;columnNo)</pre>
<div class="block">Generates Help Dialog. Use this if the columns you want to display are same as columns you want to return in result</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>frame</code> - pass the instance of frame</dd>
<dd><code>columns</code> - pass the columns to display in the HelpDialog. 
                This should be same as what you will write in Query between SELECT and FROM. 
                The return result will be same as columns
 <br>i.e. SELECT visibleColumn FROM table</dd>
<dd><code>appendQuery</code> - pass the query starting from FROM. i.e. If query is SELECT * FROM table WHERE condition, pass "FROM table WHERE condition"</dd>
<dd><code>columnNo</code> - default column selected for searching. Starting index is 0<br>
 <b> Example : </b><br>
 <code>HelpDialog dialog = new HelpDialog(frame,"*","FROM table",1);</code></dd>
</dl>
</li>
</ul>
<a name="HelpDialog-javax.swing.JFrame-java.lang.String-java.lang.String-java.lang.String-int-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>HelpDialog</h4>
<pre>public&nbsp;HelpDialog(javax.swing.JFrame&nbsp;frame,
                  java.lang.String&nbsp;visibleColumn,
                  java.lang.String&nbsp;returnColumn,
                  java.lang.String&nbsp;appendQuery,
                  int&nbsp;columnNo)</pre>
<div class="block">Generates Help Dialog. Use this if there are some hidden columns or you have different requirements to 
 show visible columns and values of columns to return</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>frame</code> - pass the instance of frame</dd>
<dd><code>visibleColumn</code> - pass the columns to display in the HelpDialog. This should be same as what you will write in Query between SELECT and FROM.
 <br>i.e. SELECT visibleColumn FROM table</dd>
<dd><code>returnColumn</code> - pass the columns to return in the HelpDialog. This should be same as what you will write in Query between SELECT and FROM.
 <br>i.e. SELECT visibleColumn FROM table</dd>
<dd><code>appendQuery</code> - pass the query starting from FROM. i.e. If query is SELECT * FROM table WHERE condition, pass "FROM table WHERE condition"</dd>
<dd><code>columnNo</code> - default column selected for searching. Starting index is 0<br>
 <b> Example : </b><br>
 <code>HelpDialog dialog = new HelpDialog(frame,"*","FROM table",1);</code></dd>
</dl>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->
<ul class="blockList">
<li class="blockList"><a name="method.detail">
<!--   -->
</a>
<h3>Method Detail</h3>
<a name="getResult--">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>getResult</h4>
<pre>public&nbsp;java.util.HashMap&lt;java.lang.String,java.lang.String&gt;&nbsp;getResult()</pre>
<div class="block">Get the result of the selected column</div>
<dl>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>returns a HashMap with keys as name of the return columns. 
 <br>If the user has closed HelpDialog. i.e. User have not selected any option, this will return null
 <b> Example :</b>
 <pre>
 <code> 
      HashMap&lt;String, String&gt; result = dialog.getResult();
      if(result == null) {
          // User has cancelled HelpDialog
      }
      else {
          // User has successfully completed operation.
          // Do your operation here
      }
 </code>
 </pre></dd>
</dl>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</body>
</html>
