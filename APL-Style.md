
## Don't Trap 0
If you trap 0 around anything more than trivial code, you have no idea if your code works the way you think it works, and it probably does not. Minimize the amount of code wrapped in a trap. Use a specific error number (like 6 for VALUE ERROR) if you can. Use a dfn with an error guard to trap trivial code. 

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