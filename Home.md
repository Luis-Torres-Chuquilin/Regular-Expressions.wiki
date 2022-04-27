<!-- @format -->

# Regular Expressions

Allow you to define text patterns thatn can be used for a variety of tasks. You can vailate data submitted by users, your code can extract parts from longer strings, you can use data into a new format.
They even maker it easier to serach your own code.

Regular expressions ar e tool for seraching and matching parts of a text by describing the patterns that shoulb be used to identify those parts.

A regular expression:

- is a set of symbols, that describes a text pattern
- Formal language interpreded by a regular expression processor
- The plural name regular expressions refers to the larger formal language of the assembles that describe text patterns.
- Are not a programming language, are used for matching, seraching and replacing text.
- Used bt programming languages

They may seem similar to a programming language, because they are a formal language, that have a defined set of rules that a computer understands, but there are no variables, they don't set values, they don't contain instructions, and they can't make decisions.

Most programming language make lots of use of regular expressions
They are importand and useful tool for working with text.

Often regular expressions are called regex for short. Sometimes you will see it written with a P at the end.

Examples:

- Test if a credit card number has the correct number of digits.
- Test if an email address is in a valid format
- You can search a document for the word color or colour
- Replace all ocurrences of Bon, Bobby, or B with Robert
- Count how many times "training" is preceded by "computer", "video", or "online".

For a phone number, the patter might be three digits, then a dash. then treee more digits, then another dash, and finally four digits.

555-973-2468

We can iuse symbols to describe the pattern. Once the patter is written the regex procesor will use our description to look for matching results.

```regex
\d\d\d-\d\d\d-\d\d\d\d

```

# Matches

The word matches is a keyword.

- A regular expression can be said to match text, if it correctly describes the text.
- You can also flip that around and say that text matches a regular expression if is correctly described by the expression.

# Notation Conventions

Regular expression

The way what we define a regular expression is writting, is ussually by putting it inside two forward slashes.
Forwards slashes are the limits that let us know that we're talking about a regular expression.

/abc/

# Modes

- Standar: /re/
  Standar just found the first match.
- Global: /re/g
  Global says match this over and over and over again throughout the document. Don't just fine the first match, find all the matches, lookg gobally.
- Case insensitive: /re/i
  Pay attenstion to whether it's uppercase or lowercase letters.
- Multiline: /re/m
  Regular expression match text that stretches across more than one line or does it have to all be on the same line. By default, it can not span more than one line. Multiline says that it can.

# GREP

Grep is a program that's very common on Unix-based system, and grep actually getss its name from [g/re/p]. You see the global flag at the beginning.
This stood for global regular expression print. To print out the results. So globally seatch for a regular expression and print out the results
