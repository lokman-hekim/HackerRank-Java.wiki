## Problem
It is New Year's Day and people are in line for the Wonderland rollercoaster ride. Each person wears a sticker indicating their initial position in the queue from _1_ to _n_. Any person can bribe the person directly in front of them to swap positions, but they still wear their original sticker. One person can bribe at most two others.

Determine the minimum number of bribes that took place to get to a given queue order. Print the number of bribes, or, if anyone has bribed more than two people, print Too chaotic.

**Example**
_q = [1,2,3,4,5,6,7,8]_  

If person _5_ bribes person _4_, the queue will look like this: _1,2,3,5,4,6,7,8_ . Only _1_ bribe is required. Print 1.  

_q = [4,1,2,3]_  

Person _4_ had to bribe _3_ people to get to the current position. Print _Too chaotic_.

**Function Description**

Complete the function minimumBribes in the editor below.

minimumBribes has the following parameter(s):

* int q[n]: the positions of the people after all bribes

**Returns**

* No value is returned. Print the minimum number of bribes necessary or _Too chaotic_ if someone has bribed more than _2_ people.  

**Input Format**

The first line contains an integer _t_, the number of test cases.

Each of the next _t_ pairs of lines are as follows:
* The first line contains an integer _t_, the number of people in the queue
* The second line has _n_ space-separated integers describing the final state of the queue.

**Constraints**  
* 1 <= t <= 10
* 1 <= n <= 10^5

**Subtasks**

For _60%_ score _1 <= n <= 10^3_  
For _100%_ score _1 <= n <= 10^5_  

**Sample Input**

    STDIN       Function  
    -----       --------  
    2           t = 2  
    5           n = 5  
    2 1 5 3 4   q = [2, 1, 5, 3, 4]  
    5           n = 5  
    2 5 1 3 4   q = [2, 5, 1, 3, 4]  

**Sample Output**

    3  
    Too chaotic  

**Explanation**

**Test Case 1**

The initial state:

    1 - 2 - 3 - 4 - 5  

After person _5_ moves one position ahead by bribing person _4_:

    1 - 2 - 3 - 5 - 4  

Now person _5_ moves another position ahead by bribing person _3_:

    1 - 2 - 5 - 3 - 4  

And person _2_ moves one position ahead by bribing person _1_:

    2 - 1 - 5 - 3 - 4  

So the final state is _2,1,5,3,4_ after three bribing operations.

**Test Case 2**

No person can bribe more than two people, yet it appears person _5_ has done so. It is not possible to achieve the input state.


**My Solution**

[Java- New Year Chaos - on Github Repo](https://github.com/lokman-hekim/HackerRank-Java/tree/master/NewYearChaos)  
