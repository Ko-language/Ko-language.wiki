## Index
 
<li>
  <a href="https://github.com/gayeon1025/Ko-language/wiki/Coding-convention#-indent-"> Indent </a>
</li>  
<li>
  <a href="https://github.com/gayeon1025/Ko-language/wiki/Coding-convention#writing-sentence"> Writing sentence </a>
</li>
<li>
  <a href="https://github.com/gayeon1025/Ko-language/wiki/Coding-convention#naming-rule"> Naming Rule </a>
</li>
<li>
  <a href="https://github.com/gayeon1025/Ko-language/wiki/Coding-convention#comment--"> Comment </a>
</li>

## Indent
Ko-language uses `tab` for indenting !

## Writing sentence
Only one sentence per line. 

Below is not permitted.  
    `int a = 3; int b = 3;`
		
## Naming Rule
* Class naming </br>
  - class naming follows Upper camel case ex) School</br>
  - '_' will replace the blank ex) Make_the_One

* Method naming(Camel Casing)  
  - Use **capital letter** to discriminate blank  
      All methods have to start their names by small letters.  
      White space (blank) is not allowed to use , instead, we will use Capital letter to recognize the blank.

   ex ) compareTo

* Variable naming(Camel Casing)  
  - Only use the name informing the meaning of the Variable 
  - You can't use meaningless word ex) int a, int abcd  
  - Use **capital letter** to discriminate blank  
      All methods have to start their names by small letters.  
      White space (blank) is not allowed to use , instead, we will use Capital letter to recognize the blank.

   ex ) resultOfTheFunction

* Naming depends on type </br>
   - Boolean </br>
     It must start with 'is' ex) isEmpty </br>

* Constant Naming </br>
  - It must be written by Capital letters only </br>
  - '_' replaces the blank ex) MAX_NUMBER </br>

* Parameter Naming </br>
  - It is same with rule of variable


## Comment  </br>
* Single line </br>
  - use // </br>
* Multiple line </br>
  - use JavaDoc formation.</br>
  - Please use it for explanation of class or method which should be described in depth.     * 
  ex) 
>       /* 
>        * HelloWorld 
>        * Welcome Ko-language 
>        */
