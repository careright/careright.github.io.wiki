<p><blockquote style="color: darkorange;">This article is part of the assessment builder guide. You will require administration access to view the pages mentioned in this article.</blockquote></p>

The assessment builder is capable of performing complex calculations. This can be use to calculate scores or to alter the visible questions all based on answers to the questions posed in the assessment. The calculations that can be performed are similar to those that are possible in a spreadsheet, but have been simplified for clarity.

Each element in an assessment has a name. A calculation can use the values entered by the user into those fields by referencing the name. The following operations can be performed in a calculation.

<table>
<tbody>
<tr><th>Operator</th><th>Meaning</th></tr>
<tr><td>+</td><td>Addition</td></tr>
<tr><td>-</td><td>Subtraction</td></tr>
<tr><td>*</td><td>Multiplication</td></tr>
<tr><td>/</td><td>Division</td></tr>
</tbody>
</table>

Calculations may also contain parenthesis to alter the order in which the expression is evaluated.
For example: `(field1+field2)*27`

The calculation system can also be used to make decisions. These are done using comparison operators.

<table>
<tbody>
<tr><th>Operator</th><th>Meaning</th></tr>
<tr><td valign="center"><p>=</p></td><td valign="center"><p>Equal to</p></td></tr>
<tr><td valign="center"><p>&lt;&gt;</p></td><td valign="center"><p>Does not equal</p></td></tr>
<tr><td valign="center"><p>&lt;</p></td><td valign="center"><p>Less than</p></td></tr>
<tr><td valign="center"><p>&lt;=</p></td><td valign="center"><p>Less than or equal to</p></td></tr>
<tr><td valign="center"><p>&gt;</p></td><td valign="center"><p>Greater than</p></td></tr>
<tr><td valign="center"><p>&gt;=</p></td><td valign="center"><p>Greater than or equal to</p></td></tr>
<tr><td valign="center"><p>and</p></td><td valign="center"><p>both conditions are true</p><p>For example: <code>gender="M" and age &gt; 50</code></p></td></tr>
<tr><td valign="center"><p>or</p></td><td valign="center"><p>either condition is true</p><p>For example: <code>gender="M" or (age &lt; 50 and age &gt; 90)</code></p></td></tr></tbody></table>


## Functions

Simple numeric calculations can be performed using the basic arithmetic operators above, however sometimes they are not enough. That is why the system also includes a set of built in functions that augment the abilities of the calculation system. These functions are as follows.

<table>
<tbody>
<tr><th>Function</th><th>Description</th></tr>
<tr><td valign="center"><p>if</p></td><td valign="center"><p>Returns one of two values depending on the value of the first.</p><p>Example:<code>if(field1=10, "it was ten", "not ten")</code></p></td></tr>
<tr><td valign="center"><p>number</p></td><td valign="center"><p>Converts the value of a given field into a number regardless of weather it is defined to contain numbers. If the field does not contain a valid number it returns 0</p></td></tr>
<tr><td valign="center"><p>decode</p></td><td valign="center"><p>Decode can be used transform one value into another.</p><p>For example:&nbsp; <code>decode(field1, "a", 1, "b", 2, "c", 3)</code></p><p>This will transform the value of field1 such that if it contains an &lsquo;a&rsquo; it should be interpreted as 1, &lsquo;b&rsquo; as 2 and &lsquo;c&rsquo; becomes 3&nbsp;</p></td></tr>
<tr><td valign="center"><p>fixed</p></td><td valign="center"><p>Formats a numeric result with the specified number of decimal places</p><p>For example: <code>fixed(field1, 2)</code></p></td></tr>
<tr><td valign="center">code</td><td valign="center">
<p>Returns the generic code value for the specified table and code</p><p>For example: <code>code("Application", "Patient")</code> will return the system defined term for a patient</p>
</td></tr>
<tr><td valign="center">hasvalue</td><td valign="center"><p>Returns true if the specified field has a value</p></td></tr>
<tr><td valign="center">not</td><td valign="center"><p>Inverts the value of passed expression</p><p>For example:&nbsp;</p><code>not(gender="M")</code></p><p>will return true for any value of gender other than <code>"M"</code></p></td></tr>
<tr><td>concat</td><td>Concat will joins strings (text) together. E..g <code>concat("C","A","T")</code> returns the string <code>"CAT"</code>. The parameters can be an expression.</td></tr>
</tbody>
</table>

If you are using Radio Boxes for a questionnaire and wish to calculate a score from the values, you need to use the NUMBER() function to change the value from a TEXT STRING to a NUMBER.

Your calculation code will look something like this:
```
number(radio_field_1)+number(radio_field_2)
```

## Advanced Functions

Contact Clintel for details on usage of the following functions:

<table>
<tbody>
<tr><td>case</td><td>hour</td></tr>
<tr><td>contains</td><td>lower</td></tr>
<tr><td>datediff</td><td>minute</td></tr>
<tr><td>day</td><td>month</td></tr>
<tr><td>dayname</td><td>monthname</td></tr>
<tr><td>dayofweek</td><td>not</td></tr>
<tr><td>dayord</td><td>now</td></tr>
<tr><td>disable</td><td>pow</td></tr>
<tr><td>enable</td><td>set</td></tr>
<tr><td>endswith</td><td>startswith</td></tr>
<tr><td>error</td><td>string</td></tr>
<tr><td>errorif</td><td>upper</td></tr>
<tr><td>formatdate</td><td>year</td></tr>
</tbody></table>


## Common example calculations

### BMI

In plain English a BMI calculation is kg/m<sup>2</sup>.

However, when translating this to a calculation, you will typically need to consider the following:

* What if the end user does not provide a height? (divide by 0)
* What precision do I need?
* What if a user inputs strings?
* What if a user for some reason puts in a negative?

The resulting function is:
```
if(number(height) > 0, fixed( weight / ((height / 100) * (height / 100)), 2 ), fixed(0, 2))
```
#### What is it doing?

* `number` forces the input to be a number, not a string; so it can be compared
* `height` must be greater than 0, otherwise when it is squared (0 x 0), the calculation will error.  `if (number(height) > 0, ...perform calculation... , ...return 0.00...)` tells the system to check the values and take one of two actions
  * `height` should not be a negative number, as this is invalid input. The above also catches this issue
* `fixed(number, 2)` translates the calculation to a fixed number, with two decimal places