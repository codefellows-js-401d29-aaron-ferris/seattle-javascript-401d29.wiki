## Insertion sort works in a simple way
  
You look at the second, and move it forward until its at the front, or until you hit a value that's less than it. Rinse and repeat all the way back.  
 
This can be incredibly slow, especially if you have a backwards array (5,4,3,2,1)  

## WHY WOULD YOU EVER USE IT THEN?
  
  If you have extra data added onto the end of an already sorted array, it can be nice to just move those specific values. Other ways of sorting can be costly and ineffective. As you get huge amounts of numbers, that becomes less and less effective, but if you are moving in and out data, it can work well