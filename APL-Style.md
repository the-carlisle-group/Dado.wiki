* [Don't nest parentheses](#don'tnestparentheses)
* [Don't use namespace scripts](#Don'tusenamespacescripts)
* [Don't use `⎕CS`](#Don'tuse`⎕CS`)
* [Don't use `⎕PATH`](#Don'tuse`⎕PATH`)
* [Don't embed assignment](#Don'tembedassignment)
* [Don't use classes](#don'tuseclasses)
* [Don't trap 0](#don'ttrap0)
* [Don't use `⍬` as a place holder for a namespace or class](#Don'tuse`⍬`asaplaceholderforanamespaceorclass)


## Don't nest parentheses
One level is fine. Even multiple non-nested pairs on a line is OK. There is nothing wrong with using parenthesis to change the order of execution (that's what they are for):

~~~
(+⌿v)÷≢v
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

   