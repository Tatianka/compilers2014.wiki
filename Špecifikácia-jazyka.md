# Teetee
Teetee ignores comments and spaces, except those which make delimiters between names and keywords. Statements are separated by new line and set-off determines the block to which statement belongs (if, while, ...). 

Name (identifier) can be any string of letters, digits and underscore, not beginning with digit. Identifiers are used to name variables and functions.

(Possible optional parts: more-line comments, tuples, structures, classes)

Keywords:
* and
* break
* continue
* delete
* do
* else
* elif
* false
* if
* in
* not
* null
* or
* structure
* true
* while

## Operators
* arithmetic: +, -, *, /, %, ^, ++, --
* logic: and, or, &, |, !
* binary: &&, ||, ~
* comparing: ==, <=, >=, =>, =<, !=, >, <
* assigning: =
* one-line comment: #

## Types
* `void`, `int`, `float`, `bool`, `string`

### array
* `type[]` - 1-dimensional
* `type[][]...[]` - n-dimensional

Indexing and resizing:
<pre>
int a[][][]           # declaration
a[5][4][3]            # resizing array
a[0,3,1] = 7          # indexing and assigning value
a[][5][]              # resizing only in one dimension, others stay the same
int b[7] = 0          # initializing array b with 7 zeroes
a[3][2] = b           # assigning an 1-dimenzional array
</pre>

### tuple (optional)
* (type1, type2, ..., typeN)

## Variable declaration
<pre>
type varname
type varname = value
type varname = varname1
</pre>

## If
<pre>
<b>if</b> condition
  statement
  statement
<b>elif</b> condition
  statement
  statement
<b>else</b>
  statement
  statement
</pre>
Shortened version with only one statement following in then or else branch:
<pre>
<b>if</b> condition ; statement
<b>else</b> ; statement
</pre>

## Loop
<pre>
<b>for</b> i <b>in</b> (start,end) <b>do</b> operation(i)       # e.g. i++, i--, i+2, i^2, i*10+12, ...
  statement
  statement
</pre>
Possible to write without `do` part, then it is `i++` by default
<pre>
<b>while</b> condition
  statement
  statement

<b>do</b>
  statement
  statement
<b>while</b> condition
</pre>

## Functions
<pre>
return_type FunctionName(type1 var1, type2 var2, ..., typeN varN)
  statement
  statement
  return expression
</pre>

## Structures (optional)
<pre>
structure s
  type varname
  type varname
</pre>
