![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 3/19/2018

Traversing a Linked list is not unlike the way TSA works. (ignoring the tsa special rules)

You start at the beginning.

You cannot go through all together as a family or as a group, you have to go one by one through the screener. This is analogous to the fact you cannot use foreach or for loop inside of it. 

The Next command is like the TSA agent calling up the next person. Once you go through TSA, you are not allowed to go back through the TSA checkpoint, you have to proceed or do whatever you do after the checkpoint.

Current screenee starts at the start of the line( head)

If the current does not contain contraband ( the value that is looked for) then move the current to the next screenee (node)

if you find the contraband, the line is broken and you need to do in-depth screening of the person. The loop is broken.

Otherwise you screen people until the end of your shift. You do one last check, because you are a good worker (see if current is pointing towards the value you  are looking for.) and if it isn't, then you are done and off (return null).