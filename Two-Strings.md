## Problem
Given two strings, determine if they share a common substring. A substring may be as small as one character.

**Example**  

_s1 = 'and'_  
_s2 = 'art'_  

These share the common substring _a_.  

_s1 = 'be'_  
_s2 = 'cat'_  

These do not share a substring.

**Function Description**

Complete the function twoStrings in the editor below.  

twoStrings has the following parameter(s):  

* string s1: a string
* string s2: another string

**Returns**

    string: either YES or NO

**Input Format**

The first line contains a single integer _p_ , the number of test cases.

The following _p_ pairs of lines are as follows:

* The first line contains string _s1_.
* The second line contains string _s2_.  

**Constraints**
* _s1_ and _s2_ consist of characters in the range ascii[a-z].
* 1 <= p <= 10
* 1 <= |s1|,|s2| <= 10^5  

**Output Format**

For each pair of strings, return YES or NO.

**Sample Input**

    2
    hello
    world
    hi
    world

**Sample Output**

    YES
    NO

**Explanation**

We have _p = 2_ pairs to check:
1. _s1 = "hello"_ , _s2 = "world"_ The substrings and _"o"_ are common to both strings.
2. _a = "hi"_, _b = "world"_. _s1_ and _s2_ share no common substrings.


**My Solution**  
[Java- Two Strings - on Github Repo](https://github.com/lokman-hekim/HackerRank-Java/tree/master/TwoStrings)  
