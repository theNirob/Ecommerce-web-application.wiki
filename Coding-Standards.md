<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=utf-8">
<meta name=Generator content="Microsoft Word 15 (filtered)">

</head>

<body lang=EN-US style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%'>Coding
Standards: (PHP)</span></b></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%'>&nbsp;</span></b></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%'>Naming
Conventions:</span></b></p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Files
Name:</span></b></p>

<p class=MsoNormal>File names which do not contain classes should be lowercased
and underscored.</p>

<p class=MsoNormal><b>Examples:</b></p>

<p class=MsoNormal>long_file_name.php</p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Variable
Name:</span></b></p>

<p class=MsoNormal>Variable name should in lower case. For multiple word
variable the should in “lower_case_with_underscores”. And for Boolean type
variable start with “is/has/have”.</p>

<p class=MsoNormal><b>Example:</b></p>

<p class=MsoNormal>$product_list= ' ';</p>

<p class=MsoNormal>$my_name= ' ';</p>

<p class=MsoNormal>$is_product_in_list= true; </p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Constants
Name:</span></b></p>

<p class=MsoNormal>Constants are usually defined on a module level and written
in all capital letters with underscores separating words.</p>

<p class=MsoNormal><b>Examples:</b></p>

<p class=MsoNormal>define('MAX_PRICE', 1);</p>

<p class=MsoNormal>define('OFFER', 1);</p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Method
Name:</span></b></p>

<p class=MsoNormal>Class names should normally use the CamelCase convention.</p>

<p class=MsoNormal>Example:</p>

<p class=MsoNormal>function functionName() {</p>

<p class=MsoNormal>  code to be executed;</p>

<p class=MsoNormal>}</p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Package
and Module Names:</span></b></p>

<p class=MsoNormal>Package or module name should in lower case and short. For
multiple word variable the should in “lower_case_with_underscores”.</p>

<p class=MsoNormal><b>Example:</b></p>

<p class=MsoNormal>$c = oci_connect('hr', 'welcome', 'localhost/XE');</p>

<p class=MsoNormal>oci_set_module_name($c, 'Home Page');</p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Class
Name:</span></b></p>

<p class=MsoNormal>Class names should normally use the CamelCase convention.</p>

<p class=MsoNormal><b>Example:</b></p>

<p class=MsoNormal>class MyClass {</p>

<p class=MsoNormal>}</p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Exception
Names:</span></b></p>

<p class=MsoNormal>For exception naming use the Pascal Casing convention.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%'>Other
Conventions:</span></b></p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>PHP Tags:</span></b></p>

<p class=MsoNormal>Always use long tags (&lt;?php   ?&gt;).</p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Indentation:
</span></b></p>

<p class=MsoNormal>We choose to use 4-space indentation.</p>

<p class=MsoNormal><b>Example:</b></p>

<p class=MsoNormal>$matches = array_intersect_key(</p>

<p class=MsoNormal>    $this-&gt;_listeners,</p>

<p class=MsoNormal>    array_flip(</p>

<p class=MsoNormal>        preg_grep($matchPattern,
array_keys($this-&gt;_listeners), 0)</p>

<p class=MsoNormal>    )</p>

<p class=MsoNormal>);</p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Member
Visibility:</span></b></p>

<p class=MsoNormal>Use PHP’s public, protected and private keywords for methods
and variables.</p>

<p class=MsoNormal><b><span style='font-size:12.0pt;line-height:107%'>Function
Calls: </span></b></p>

<p class=MsoNormal>Functions are called without space between function name and
starting parenthesis. one space between every parameter of a function call.</p>

<p class=MsoNormal><b>Example:</b></p>

<p class=MsoNormal>$var = foo($bar, $bar2, $bar3);</p>

</div>

</body>

</html>