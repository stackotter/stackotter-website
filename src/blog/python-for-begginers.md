---
year: 2026
month: 12
day: 24
---
# Python for Begginers

Welcome to a **comprehensive** Python tutorial written by my 11 year old self in late 2015!

Read the original source material if you dare, or a transcription of the work.

*A collection of my favourite excerpts can be found [below the tutorial](#favourite-excerpts).*

<style>
  #mode-selection:has(> #option-transcription:checked) + #transcription {
    display: block;
  }

  #mode-selection:has(> #option-transcription:checked) + #transcription + #original {
    display: none;
  }

  #mode-selection:has(> #option-original:checked) + #transcription {
    display: none;
  }

  #mode-selection:has(> #option-original:checked) + #transcription + #original {
    display: block;
  }

  #mode-selection {
    margin-bottom: 1rem;
  }

  #transcription > p, #transcription > h1, #transcription > h2, #transcription > h3 {
    font-family: "Comic Sans MS", "Chalkboard SE", "Comic Neue", sans-serif !important;
  }

  #transcription pre {
    --line-number-width: 1ch;

    width: 100%;
    background: white !important;
    color: #42d;
    padding: 0;
    counter-reset: line;
    left: calc((var(--line-number-width) + 0.4rem) * -1);
  }

  @media (max-width: 45rem) {
    #transcription pre {
      left: 0;
    }
  }

  #transcription pre:has(> span:nth-child(10)) {
    --line-number-width: 2ch;
  }

  #transcription pre > span:before {
    content: "";
    counter-increment: line;
    content: counter(line);
    margin-right: 0.4rem;
    width: var(--line-number-width);
    display: inline-block;
    color: #777;
  }

  #transcription > h1 {
    text-align: center !important;
  }
</style>

<div id="mode-selection">
  <input type="radio" name="mode" id="option-original" value="original" checked="checked">
  <label for="option-original">Original</label>
  &nbsp;
  <input type="radio" name="mode" id="option-transcription" value="transcription">
  <label for="option-transcription">Transcription</label>
</div>

<div id="transcription">

<h1>Python<br>for<br>Begginers</h1>

## 1. "Hello World"

<pre>
<span>print("Hello World")</span>
</pre>

prints "Hello World" to the screen.

## 2. Storing data

<pre>
<span>text = "Hello World"</span>
<span>print(text)</span>
</pre>

Stores "Hello World" as text and then prints text to the screen. It evaluates `text` to "Hello World". You can use any name. I just chose `text` because it makes sense.

## 3. Input

<pre>
<span>print("What is your name?")</span>
<span>name = input('')</span>
</pre>

Or you can do:

<pre>
<span>name = input("What is your name? ")</span>
</pre>

Both programs get the user to tell it their name but I prefer the first one because it gets the user to enter the answer on the next line which I think is neater. If you do the second one always make sure to put a space after the question so that there is a gap between were the question is and where the answer is. Both ways store the users input in a variable called name

## 4. adding strings

<pre>
<span>string1 = "Hello"</span>
<span>string2 = "World"</span>
<span>string3 = string1 + " " + string2</span>
<span>print(string3)</span>
</pre>

or you can do:

<pre>
<span>string1 = "Hello"</span>
<span>string2 = "World"</span>
<span>print(string1 + " " + string2)</span>
</pre>

I prefer the second way because it is quicker but the first way gives exactly the same outcome. Make sure that you add a space inbetween the two strings so that there is a space between the two strings.

## 5. Printing numbers

<pre>
<span>num = 5</span>
<span>print(str(5))</span>
</pre>

or you can do:

<pre>
<span>num = 5</span>
<span>num = str(num)</span>
<span>print(num)</span>
</pre>

I prefer the first one because it is quicker but you can do either one. str( ) turns the integer inbetween the brackets into a string. If `num = "5"` you do not need to convert it a string since it is already a string. You can convert `"5"` back into an integer by doing: `int("5")` or if `"5"` is stored as `num`: `int(num)`.

## 6. Strings vs Integers

<pre>
<span>string1 = "5"</span>
<span>string2 = "6"</span>
<span></span>
<span>print(string1 + string2)</span>
<span></span>
<span>num1 = 5</span>
<span>num2 = 6</span>
<span></span>
<span>print(num1 + num2)</span>
</pre>

If you run this program it will first print "56" & then on the next line it will print "11". As you can see doing maths with strings is quite different than normal maths. Doing maths with strings is kind of boring because you can only add them together you can't do anything else. Doing maths with integers is just like normal maths that you learn at school.

## 7. Maths

<pre>
<span>print(str(1+2))</span>
<span>print(str(1-2))</span>
<span>print(str(2*5))</span>
<span>print(str(5/2))</span>
</pre>

As you can see + & - are the same but × & ÷ are changed to * & /. * & / still do the same thing as × & ÷ its just there are't × & ÷ keys on the key board.

## 8. if, elif & else

<pre>
<span>print("What is your age?")</span>
<span>age = input("")</span>
<span></span>
<span>if (age == "5"):</span>
<span>    print("Hello")</span>
<span></span>
<span>elif (int(age) > 18):</span>
<span>    print("You can drive")</span>
<span></span>
<span>else:</span>
<span>    print("You are not 5 & you don't have a drivers license")</span>
</pre>

Firstly this program gathers your age it then checks if you are 5. If you are 5 then it prints "Hello" and the program ends otherwise it keeps running the program. The elif statement only runs if the if statement didn't make sense. The elif statement checks if `int(age)` is greater than 17 is greater than 17. If your age is > 17 it prints "You can drive". You can have as many if & elif statements as you want. If all the other statements where incorrect it runs the else statement.

## 9. While loops

<pre>
<span>Quit = False</span>
<span>while (Quit != True):</span>
<span>    print("Do you want to quite?")</span>
<span>    Q = input("")</span>
<span>    if (Q == "yes"):</span>
<span>        Quit = True</span>
<span>    else:</span>
<span>        Quit = False</span>
<span></span>
<span>print("Bye")</span>
</pre>

This program will keep asking the user if they want to quite until they say "yes". When they say "yes" it stops the while loop and prints "Bye". != means not equal so the statement inside the brackets means while Quit is not equal to True. Make sure that in if or elif statements that when you are checking if something equals something else you use double equals signs lik this! `if (5==5): print("5 = 5")`

## 10. Functions

<pre>
<span>def HelloWorld():</span>
<span>    print("Hello World")</span>
<span></span>
<span>HelloWorld()</span>
<span>HelloWorld()</span>
<span>HelloWorld()</span>
<span>HelloWorld()</span>
<span>HelloWorld()</span>
</pre>

This program creates a function called HelloWorld that prints "Hello World". If you only define the function it does nothing. To run the function you type the function name and put some brackets after it. In this program you call HelloWorld 5 times so the program should print "Hello World" 5 times

## 11. Parameters

<pre>
<span>def Add(num1, num2):</span>
<span>    return num1 + num2</span>
<span></span>
<span>print(str(Add(1, 2)))</span>
</pre>

This program makes a function called "Add" that needs two parameters, num1 & num2. When you call "Add" you need put two numbers between the brackets seperated by a comma. "Add" then adds the two numbers between the brackets together. The program returns the answer to the print statement. The print statement then prints the answer to the screen. There is also a `str()` in there to convert the answer to a string. An example of an inbuilt function that is built into python is `print()`. Print() has one parameter. This parameter is the string that it prints to the screen for you.

## 12. For Loops

<pre>
<span>for i in range(0, 6):</span>
<span>    print("Hello, " + str(i))</span>
</pre>

This program will print "Hello, [i]" 5 times where [i] is replaced with the number of times the program has ran the loop so far. To make the loop run more times just increase the second parameter of range(). Every time the for loop runs the for loop automatically increases i by 1.

## 13. Lists

<pre>
<span>c = [5, 9, 6, 3, 5, 2, 10]</span>
<span>print(str(len(c)))</span>
<span>print(str(c[0]))</span>
<span>print(str(c[1]))</span>
<span>print(str(c[-1]))</span>
<span>print(c)</span>
<span>c.append(1)</span>
<span>print(c)</span>
</pre>

## __Extra Python Projects__

### 1. Guessing game

<pre>
<span>import random</span>
<span>numberstoguess = input("How many numbers do you want to guess from?")</span>
<span>while (quit == False):</span>
<span>    randnum = random.randrange(0, numberstoguess)</span>
<span>    while (num != randnum):</span>
<span>        print("Guess a number")</span>
<span>        num = input()</span>
<span>        num = str(num)</span>
<span>        if (num != int(randnum)):</span>
<span>            print("Incorrect")</span>
<span>    print("Correct!")</span>
<span>    print("Do you want to play again?")</span>
<span>    quit = input("")</span>
<span>    if (quit.lower() == "yes"):</span>
<span>        quit = False</span>
<span>    else:</span>
<span>        quit = True</span>
<span>print("Bye")</span>
</pre>

This is a very simple game. It generates a random number & gets the user to keep guessing until they guess correctly it then asks the user if they want to play again. If they say yes it plays again if they say no it exits the while loop, prints "Bye" and finishes the program. You should also try making the program tell the user wheter its number is greater or less than the number guessed.

</div>

<div id="original">

![Page 1](/blog/python-for-begginers/page1.webp)

![Page 2](/blog/python-for-begginers/page2.webp)

![Page 3](/blog/python-for-begginers/page3.webp)

![Page 4](/blog/python-for-begginers/page4.webp)

![Page 5](/blog/python-for-begginers/page5.webp)

![Page 6](/blog/python-for-begginers/page6.webp)

![Page 7](/blog/python-for-begginers/page7.webp)

</div>

## Favourite excerpts

*You can use any name. I just chose text because it makes sense.* (section 2)

*Make sure that you add a space inbetween the two strings so that there is a space between the two strings.* (section 4)

*Doing maths with strings is kind of boring because you can only add them together you can’t do anything else. Doing maths with integers is just like normal maths that you learn at school.* (section 6)

*The elif statement only runs if the if statement didn’t make sense.* (section 8)
