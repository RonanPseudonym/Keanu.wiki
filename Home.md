## Intro

Welcome to the Keanu language!
Keanu is a very serious and professional language that prioritizes readability and modernness above all else. That's why we've chosen to adopt a lexicon extremely familiar to most of you: that of the funny lolz memes.

Every Keanu file is ended with a `.keanu` extension. Files can be run simply with `[executable, aka ./a.out] [filename]`.

To run Keanu on your machine, run the `make` command in the Keanu directory.

## Syntax

Keanu features rich, unique syntax. Here's a basic walkthrough:

### Delaration

Variables are declared with the syntax: 
```
oh lawd [name] comin
```
Every variable must be uppercase, in order to best simulate screaming.

Every variable is a signed integer, which can be used to store a character in ASCII form as well as a number. 

### Assignment

You can assign a variable with the `is` keyword. For example:
```
CHUNGUS is [x]
```
You can put three different things in the x field: another variable, a number, and a keyword. These can be linked, like: 
```
CHUNGUS is 69 and FLOPPA and based
```

Using `FLOPPA` in this field increments `CHUNGUS` by `FLOPPA`.

Numbers increment a variable by the specified amount. The numbers supported at the moment are:
```
[34, 41, 42, 69, 420, 666]
```

A positive keyword, like `poggers`, will increment CHUNGUS by one. Negative keywords, like `virgin`, will decrement it by one. 

Here are the supported incrementing keywords:
```
["chad", "based", "redpilled", "poggers", "foot", "chungus", "keanu", "elon", "musk", "harambe"]
```

And the decrementing keywords:
```
["virgin", "cringe", "bluepilled", "woman", "tiktok", "sus", "l"]
```

The `ded` keyword will set the value of your variable to zero, and the `floop` keyword will flip the signing.

The `communist` keyword will conjoin two numbers, like so:
```
CHUNGUS is communist FLOPPA
```
If `CHUNGUS` is 3 and `FLOPPA` is 2, the result will be `32`.

```
 CHUNGUS     FLOPPA 
 -------    -------
|   3   |  |   2   |
 -------    -------
     |        |
     \-> 32 <-/
```

Finally, the `ratio` keyword will multiply your variable by two. Please note this ignores Order of Operations and is purely procedural, much like how people do math on Reddit.

### Random
The `im so random` keyword will increment the proceeding variable by a pseudorandom number from 1 to 100, seeded with the startup time of the program. It's used like this:

```
CHUNGUS is soooo random
```

Please note the 4 (four) `o`s, any other number of `o`s will not suffice.

### I/O
Output is rendered with the `gimme some` statement. For example:
```
gimme some CHUNGUS
````

This will print the ASCII value of `CHUNGUS`, without a line termination. To print `CHUNGUS` as an integer, suffix the command with `fr`.

To print a space, use the 
```
gimme some space man
``` 
Command. Similarly, to print a newline use:
```
gimme some new shit
```

Input is taken with the `mmm whatcha say` keyword. It will ask for a character with the `> ` prompt, and return the ASCII value of the inputted character. It will then increment the specified variable by that amount. It's used like any other variable modifier. For example:

```
CHUNGUS is mmm whatcha say
```

### Conditionals

Keanu has support for the equivalent of C's if statements, written like: 
```is CHUNGUS [operation] FLOPPA```. Conditionals are ended with the `nvm` keyword. They do not chain.

Valid operations, written alongside their C equivalents:
```
more based than | >
less based than | <
as based as     | ==
not as based as | !=
ratio           | a % b == 0
```

So, a simple if statement would be structured like:

```
is CHUNGUS more based than FLOPPA
    ...
nvm
```

### Loops

Keanu supports infinite loops, denoted with `wakanda forever`. Like conditionals, they are terminated with `nvm`. Loops will run until they encounter an `aight imma head out` keyword, at which point they terminate.

## Example programs:

This program prints 'HI':
```
oh lawd FLOPPA comin
oh lawd SPRONKUS comin

FLOPPA is 69 and redpilled and based and poggers
SPRONKUS is FLOPPA and redpilled

gimme some FLOPPA 
gimme some SPRONKUS
```

This prints the numbers from 1 to 420:
```
oh lawd N comin
oh lawd BASEDCHECK comin

BASEDCHECK is 420

wakanda forever
    N is poggers
    gimme some n fr

    is N more based than BASEDCHECK
        aight imma head out
    nvm
nvm
```

This is a FizzBuzz program:
```
oh lawd F comin
oh lawd I comin

oh lawd B comin
oh lawd U comin

oh lawd Z comin



F is 69 and based
I is 42 and ratio and redpilled and based and poggers and chad and chungus and keanu and elon and musk and harambe and redpilled and based and poggers and chad and chungus and keanu and elon and musk and harambe and redpilled and based and poggers

B is 69 and cringe and virgin and bluepilled
U is I and redpilled and based and poggers and chad and chungus and keanu and elon and musk and harambe and redpilled and based and poggers

Z is U and redpilled and based and poggers and chad and chungus 



oh lawd THREE comin
oh lawd FIVE comin
oh lawd ONEHUNDRED comin



THREE is based and redpilled and poggers
FIVE is THREE and based and poggers
ONEHUNDRED is I and cringe and tiktok and woman and bluepilled and virgin

gimme some F
gimme some I
gimme some Z
gimme some Z
gimme some B
gimme some U
gimme some Z
gimme some Z

gimme some new shit
gimme some new shit

oh lawd CHUNGUS comin

wakanda forever
    is CHUNGUS as based as ONEHUNDRED
        aight imma head out
    nvm

    CHUNGUS is poggers

    gimme some new shit

    gimme some CHUNGUS fr
    gimme some space man

    is CHUNGUS ratio THREE
        gimme some F
        gimme some I
        gimme some Z
        gimme some Z
    nvm

    is CHUNGUS ratio FIVE
        gimme some B
        gimme some U
        gimme some Z
        gimme some Z
    nvm
nvm

gimme some new shit
```

Thank you for supporting the Keanu project, and have a nice day.