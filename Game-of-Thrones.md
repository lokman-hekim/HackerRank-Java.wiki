## Problem
Dothraki are planning an attack to usurp King Robert's throne. King Robert learns of this conspiracy from Raven and plans to lock the single door through which the enemy can enter his kingdom.

But, to lock the door he needs a key that is an anagram of a palindrome. He starts to go through his box of strings, checking to see if they can be rearranged into a palindrome. Given a string, determine if it can be rearranged into a palindrome. Return the string **YES** or **NO**.

**Example**  

_S="aabbccdd"_
One way this can be arranged into a palindrome is _abcddcba_ . Return **YES**.

**Function Description**  

Complete the gameOfThrones function below.

gameOfThrones has the following parameter(s):

* string s: a string to analyze

**Returns**

    string: either _YES _or _NO_

**Input Format**  
  
A single line which contains _s_.

**Constraints**
* 1 <= |s| <= 10^5
* s contains only lowercase letters in the range _ascii[a..z]_

**Sample Input 0**

    aaabbbb

**Sample Output 0**

    YES

**Explanation 0**

A palindromic permutation of the given string is bbaaabb.

**Sample Input 1**

    cdefghmnopqrstuvw

**Sample Output 1**

    NO

**Explanation 1**

Palindromes longer than 1 character are made up of pairs of characters. There are none here.

**Sample Input 2**

    cdcdcdcdeeeef

**Sample Output 2**

    YES

**Explanation 2**

An example palindrome from the string: ddcceefeeccdd.  

**My Solution**

[C#.Net- Game Of Thrones 1 - on Github Repo](https://github.com/lokman-hekim/HackerRank-Java/tree/main/GameOfThrones) 