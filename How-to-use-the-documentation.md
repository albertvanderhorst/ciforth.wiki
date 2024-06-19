# Use of the documentation
One of the most productive programmers I ever met had the habit of reading the documentation of each product he used whole sale for the first time. In this way he was able to locate items. You could do that without too much effort, because the documentation of ciforth is relatively small. Moreover you can probably skip the chapters about assembler en optimisation. This applies to the pdf and the ps-printed manual and info alike.

## Concepts are important
The most important is the section Concepts of the Manual chapter, merely two pages. You probably can't get far without it. There is a separate index for concepts in the documentation (except info). If you didn't follow the install instruction in the README's, you must start with options (-i). 

## Getting an overview
The pdf-format is the most handy, especially if you have a collapsible side pane with the chapters and subdivisions.
The glossary documentation is divided in wordsets, words that are similar, or have related functions.
Open de pdf-file and uncollapse glossary. Click on each section successively, and read the characterisation of the wordset. Even if done once, you are probably able to find a function. Equally important is the conclusion that a function is not available. E.g. there is a limited set of words that add entries to the dictionary. If it is not in the wordset DEFINING, then it is not there full stop. 
This is not quite the same as reading the documentation in full, but it gets you more than halfway. 

## What is available
ciforth doesn't pretend to supply all words imaginable. The Forth word index helps. You can always try WANT to find if the word happens to be in the library.

## While programming
The html-file serve a different purpose. It has an alphabetic index of words up front. This brings up the exact desciption of a word at a mouse click while you are programming. Related words are hyperlinked via the also-section. The words are organized by wordset, and the desciptions are there also as a reminder, but nothing more.