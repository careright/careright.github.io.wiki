<p><blockquote style="color: darkorange;">This article is part of the assessment builder guide. You will require administration access to view the pages mentioned in this article.</blockquote></p>

<p>The assessment builder is capable of performing complex calculations. This can be use to calculate scores or to alter the visible questions all based on answers to the questions posed in the assessment. The calculations that can be performed are similar to those that are possible in a spreadsheet, but have been simplified for clarity.</p>

<p>Each element in an assessment has a name. A calculation can use the values entered by the user into those fields by referencing the name. The following operations can be performed in a calculation.</p>

<table border="1" cellspacing="2" style="margin-right: calc(14%); width: 86%;">
<tbody>
<tr><td valign="center"><p style="text-align: center;"><strong>Operator</strong></p></td><td style="width: 78.9826%;" valign="center"><p><strong>Meaning</strong></p></td></tr>
<tr><td valign="center"><p style="text-align: center;">+</p></td><td style="width: 78.9826%;" valign="center"><p>Addition</p></td></tr>
<tr><td valign="center"><p style="text-align: center;">-</p></td><td style="width: 78.9826%;" valign="center"><p>Subtraction</p></td></tr>
<tr><td valign="center"><p style="text-align: center;">*</p></td><td style="width: 78.9826%;" valign="center"><p>Multiplication</p></td></tr>
<tr><td valign="center"><p style="text-align: center;">/</p></td><td style="width: 78.9826%;" valign="center"><p>Division</p></td></tr></tbody></table><p><br></p><p>Calculations may also contain parenthesis to alter the order in which the expression is evaluated.&nbsp;</p><p>For example:&nbsp;</p><pre>(field1+field2)*27</pre><p>The calculation system can also be used to make decisions. These are done using comparison operators.</p><table border="1" cellspacing="2" style="margin-right: calc(14%); width: 86%;"><tbody><tr><td style="width: 20.4284%; background-color: rgb(204, 204, 204);" valign="center"><p style="text-align: center;"><strong>Operator</strong></p></td><td style="width: 79.4377%; background-color: rgb(204, 204, 204);" valign="center"><p><strong>Meaning</strong></p></td></tr>
<tr><td style="width: 20.4284%;" valign="center"><p style="text-align: center;">=</p></td><td style="width: 79.4377%;" valign="center"><p>Equal to</p></td></tr>
<tr><td style="width: 20.4284%;" valign="center"><p style="text-align: center;">&lt;&gt;</p></td><td style="width: 79.4377%;" valign="center"><p>Does not equal</p></td></tr>
<tr><td style="width: 20.4284%;" valign="center"><p style="text-align: center;">&lt;</p></td><td style="width: 79.4377%;" valign="center"><p>Less than</p></td></tr>
<tr><td style="width: 20.4284%;" valign="center"><p style="text-align: center;">&lt;=</p></td><td style="width: 79.4377%;" valign="center"><p>Less than or equal to</p></td></tr>
<tr><td style="width: 20.4284%;" valign="center"><p style="text-align: center;">&gt;</p></td><td style="width: 79.4377%;" valign="center"><p>Greater than</p></td></tr>
<tr><td style="width: 20.4284%;" valign="center"><p style="text-align: center;">&gt;=</p></td><td style="width: 79.4377%;" valign="center"><p>Greater than or equal to</p></td></tr>
<tr><td style="width: 20.4284%;" valign="center"><p style="text-align: center;">and</p></td><td style="width: 79.4377%;" valign="center"><p>both conditions are true</p><p>For example:&nbsp;</p><p>gender=&#39;M&#39; and age &gt; 50</p></td></tr>
<tr><td style="width: 20.4284%;" valign="center"><p style="text-align: center;">or</p></td><td style="width: 79.4377%;" valign="center"><p>either condition is true</p><p>For example:&nbsp;</p><p>gender=&#39;M&#39; or (age &lt; 50 and age &gt; 90)</p></td></tr></tbody></table><h2>Functions</h2><p>Simple numeric calculations can be performed using the basic arithmetic operators above, however sometimes they are not enough. That is why the system also includes a set of built in functions that augment the abilities of the calculation system. These functions are as follows&nbsp;</p><table border="1" cellspacing="2"><tbody><tr><td style="background-color: rgb(204, 204, 204);" valign="center" width="17.68033946251768%"><p><strong>Function</strong></p></td><td style="background-color: rgb(204, 204, 204);" valign="center" width="82.31966053748232%"><p><strong>Description</strong></p></td></tr>
<tr><td valign="center" width="17.68033946251768%"><p>if</p></td><td valign="center" width="82.31966053748232%"><p>Returns one of two values depending on the value of the first.</p><p>Example:</p><p>if(field1=10, &#39;it was ten&#39;, &#39;not ten&#39;)</p></td></tr>
<tr><td valign="center" width="17.68033946251768%"><p>number</p></td><td valign="center" width="82.31966053748232%"><p>Converts the value of a given field into a number regardless of weather it is defined to contain numbers. If the field does not contain a valid number it returns 0</p></td></tr>
<tr><td valign="center" width="17.68033946251768%"><p>decode</p></td><td valign="center" width="82.31966053748232%"><p>Decode can be used transform one value into another.</p><p>For example:&nbsp;</p><p>&nbsp; decode(field1, &#39;a&#39;, 1, &#39;b&#39;, 2, &#39;c&#39;, 3)</p><p>This will transform the value of field1 such that if it contains an &lsquo;a&rsquo; it should be interpreted as 1, &lsquo;b&rsquo; as 2 and &lsquo;c&rsquo; becomes 3&nbsp;</p></td></tr>
<tr><td valign="center" width="17.68033946251768%"><p>fixed</p></td><td valign="center" width="82.31966053748232%"><p>Formats a numeric result with the specified number of decimal places</p><p>For example:&nbsp;</p><p>&nbsp; Fixed(field1, 2)</p></td></tr>
<tr><td valign="center" width="17.68033946251768%"><p>code</p></td><td valign="center" width="82.31966053748232%"><p>Returns the generic code value for the specified table and code</p><p>For example:&nbsp;</p><p>code(&#39;Application&#39;, &#39;Patient&#39;)</p><p>will return the system defined term for a patient&nbsp;</p></td></tr>
<tr><td valign="center" width="17.68033946251768%"><p>hasvalue</p></td><td valign="center" width="82.31966053748232%"><p>Returns true if the specified field has a value</p></td></tr>
<tr><td valign="center" width="17.68033946251768%"><p>not</p></td><td valign="center" width="82.31966053748232%"><p>Inverts the value of passed expression</p><p>For example:&nbsp;</p><p>not(gender=&#39;M&#39;)</p><p>will return true for any value of gender other than &lsquo;M&rsquo;</p></td></tr>
<tr><td>concat</td><td>Concat will joins strings (text) together. E..g concat(&#39;C&#39;,&#39;A&#39;,&#39;T&#39;) returns the string &#39;CAT&#39;. The parameters can be an expression.</td></tr></tbody></table><p>If you are using Radio Boxes for a questionnaire and wish to calculate a score from the values, you need to use the NUMBER() function to change the value from a TEXT STRING to a NUMBER.</p><p>Your calculation code will look something like this:&nbsp;</p><pre><em>number(radio_field_1)+number(radio_field_2)</em></pre><h2>Advanced Functions</h2><p>Contact Clintel for details on usage of the following functions:</p><table border="0" cellspacing="0" class="table-bordered" style="margin-right: calc(46%); width: 54%;"><tbody><tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>case</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>hour</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>contains</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>lower</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>datediff</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>minute</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>day</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>month</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>dayname</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>monthname</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>dayofweek</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>not</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>dayord</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>now</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>disable</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>pow</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>enable</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>set</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>endswith</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>startswith</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>error</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>string</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>errorif</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>upper</p></td></tr>
<tr><td style="width: 48.7719%;" valign="top" width="24.787935909519323%"><p>formatdate</p></td><td style="width: 50.8772%;" valign="top" width="75.21206409048068%"><p>year</p></td></tr></tbody></table>
	</div>

## Common example calculations

### BMI

In plain english a BMI calculation is kg/m<sup>2</sup>.

However, when translating this to a calculation, you will typically need to consider the following:

* What if the end user does not provide a height? (divide by 0)
* What precision do I need?
* What if a user inputs strings?
* What if a user for some reason puts in a negative?

The resulting function is:
```
if(number(height) > 0, fixed( weight / ((height / 100) * (height / 100)), 2 ), fixed(0, 2))
```
