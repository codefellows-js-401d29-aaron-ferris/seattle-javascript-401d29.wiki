![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/1/2018  

There are many ways to store passwords, and as many ways as there are to do something correctly, there are just as many to do it incorrectly. This will go over some of those methods.

#### Bad solution 1: Plain text
* If hacked makes all information open for all users.
* Used by some companies, even sony did in 2011
#### Bad Solution 2: sha1
*supposed to be 1 way, but its not exactly that 1 way. All they ahve to do is to keep guessing until they find a match
#### Bad Solution 3: sha1(FIXED_SALT + password)
* affixes random solutions on the front
* if they have access to your code, they will have access to the specific salt. 
* hackers can create hash tables
#### Bad Solution 4: sha1(PER_USER_SALT + password)
* benefit hacker has to try each user 1 by 1.
* the difficulties means the hacker needs more cpu hours which can be purchased 
* can be cracked with hard hours of work.
#### Current good solution: bcrypt(password)
* able to compute about 10,000x slower than sha1().
* speed doesn't create a problem with user experience, but makes trying passwords excessive times take longer.
* executes internal encryption hash
* you can scale it further to do more if you need.
* uses per-user-salt to discourage rainbow tables