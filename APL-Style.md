* [Don't use trad functions and control structures](#don'tusetradfunctionsandcontrolstructures)
* [Don't nest control structures](#don'tnestcontrolstructures)
* [Don't nest parentheses](#don'tnestparentheses)
* [Don't use namespace scripts](#Don'tusenamespacescripts)
* [Don't use `⎕CS`](#Don'tuse`⎕CS`)
* [Don't use `⎕PATH`](#Don'tuse`⎕PATH`)
* [Don't embed assignment](#Don'tembedassignment)
* [Don't use classes](#don'tuseclasses)
* [Don't trap 0](#don'ttrap0)
* [Don't use `⍬` as a place holder for a namespace or class](#Don'tuse`⍬`asaplaceholderforanamespaceorclass)
* [Don't abbreviate names](#don'tabbreviatenames)
* [Don't use long names for short-lived variables](#don'tuselongnamesforshort-livedvariables)
* [Don't use short names for long-lived variables](#don'tuseshortnamesforlong-livedvariables)

## Don't use trad functions and control structures
There is almost never a reason to use a trad function. 
First, naming things is difficult (one of the hardest tasks in programming someone famous once said). Dfns name your arguments for you, and do not require you to name your result. That is three difficult decisions that are made for you, every time you write a function, by the wisdom of our ancestors. 

More importantly, the biggest problem with traditional functions are control structures. Control structures make it much too easy to accumulate technical dept, and much too easy to write really long, meandering functions. When a bug or design issue is encountered it is tempting to just `:If :Then :Else` around it, or worse yet, `:Trap 0` around it, when re-thinking and refactoring should be done. But the heart of the problem is that control structures let us avoid naming a new function. As noted, naming is hard, and programmers are lazy. Wherever a control structure is used to avoid naming a new function, we see an ill-defined comment that attempts to accomplish the task. Let your functions do the talking!
Use dfns, and let you functions themselves be the control structures. If your functions are well-named, there is almost no need to comment the code.     

## Don't nest control structures
[Don't use control structures](#don'tusetradfunctionsandcontrolstructures). But if you must, don't nest them.

## Don't nest parentheses
One level is fine. Even multiple non-nested pairs on a line is OK. There is nothing wrong with using parenthesis to change the order of execution (that's what they are for):

~~~
(+/⍵)÷⍴⍵
~~~


## Don't use namespace scripts

## Don't use `⎕CS`

## Don't use `⎕PATH`

## Don't embed assignment
Unless you are doing code golf. 

## Don't use classes
Don't use classes unless you intend to properly encapsulate. That is, if your class definition begins with 50 public fields, and you can't be bothered to write the getters and setters to that would make them properties, what's the point? This would eliminate 99.9 percent of all classes ever written in Dyalog APL. Use regular functions in a (named) namespace to act as methods of a class. Use unnamed namespaces for instances. Pass the the instance to the method as the left argument. Thus, instead of writing;

~~~
  i.MethodName x
~~~

we would write:

~~~
  i MethodName x
~~~

## Don't trap 0
If you trap 0 around anything more than trivial code, you have no idea if your code works the way you think it works, and it probably does not. Minimize the amount of code wrapped in a trap. Use a specific error number (like 6 for VALUE ERROR) if you can. If you must trap, use a dfn with a specific error guard to trap trivial code. 

### Bad
~~~
:Trap 0
     :For name :In (¯1+⍸'.'=n,'.')↑¨n
         :If 9.1≠nc 
             name ⎕NS''
         :EndIf
    :EndFor
:Else
    r←⍬
:EndTrap
~~~

### Good 
~~~
{6::'' ⋄ ⍵.Name}
~~~

## Don't use `⍬` as a place holder for a namespace or class 
Use 0 instead. Namespaces and classes are scalar items and may be compared with each other or any scaler with `=` rather than `≡`.  Inserting a `⍬` into an array of namespaces increases the depth, and makes many operations more complex. A zero keeps the depth at 1. Thus a zero is a perfect value to use for a missing or unknown instance of a class or namespace. 

### Compare
~~~
     0=(⎕NS '') 0 (⎕NS '') 
0 1 0
     (⊂⍬)≡¨(⎕NS'') ⍬ (⎕NS'')
0 1 0
~~~

## Don't abbreviate names
In the proper circumstances, the letter `d` is an excellent name. Again, in the proper circumstances, the string `NextRateAdjustmentDate` may be an excellent name, as is the string `NRADate`. These names have in common the following property: they may be spoken over the phone, and the hearer has a reasonable chance of understanding what is being communicated. The string `NxtRtAdjDt` is _never_ a good name. It sows confusion. It is the Voldemort of names by force: it must not be spoken because it cannot be spoken. 

## Don't use long names for short-lived variables
In dfns, the left argument is `⍺`, and the right argument is `⍵`. Not `alpha` and `omega`, but `⍺` and `⍵`. The 26 individual letters of the alphabet provide the next best 26 choices for local variable names. If you need more, your function is probably trying to do too much.  Long names obscure the relationship between primitive functions, and make anything more than a trivial expressions hard to read. 

## Don't use short names for long-lived variables
Use long, descriptive names for long-lived variables. A long-lived variable is is either a global or semi-global (both of which should generally be avoided), or a property or field in class, or a variable in an unnamed namespace.  Marshal long variables names into short names by assignment when you don't want long names for short-lived variables.  


 

