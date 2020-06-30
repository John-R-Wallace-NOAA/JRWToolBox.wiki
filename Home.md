 # Creating a bulletproof index for the for() loop in R

From the R help for the control-flow construct for(): 


    Usage
    for(var in seq) expr
    …
    “You can assign to var within the body of the loop, but this will not affect the next iteration.
       When the loop terminates, var remains as a variable containing its latest value.”


Hence, there is an index on the elements of 'seq' that remains hidden in memory. The variable 'var' is assigned the value of the current 'seq' element in the '.GlobalEnv' and can be changed or deleted. The next iteration of the loop assigns 'var' the next element of 'seq', so the previous value of 'var' (potentially changed) is irrelevant. 

This process allows the same looping index to be used by an embedded loop:


    for( i in 1:5 ) {

       cat("\nOuter index i:", i, "\n")
   
       for ( i in c(4, 6)) 
          cat("\n   Inner index i:", i, "\n")
    }


The problem arises when you want to use the outer loop's index after the embedded loop is finished:

    for( i in 1:3 ) {

       cat("\nOuter index i:", i, "\n")
   
         for ( i in c(4, 6)) 
           cat("\n   Inner index i:", i, "\n") 
     
       cat("\n'i' index after embedded loop:", i, "\n")
    }

Simple changing the inner loop's index name addresses this issue, but what if a black box function removes or changes your index value or in the extreme removes all files in '.GlobalEnv'? 

Here the outer loop index is saved outside of R and reinstalled after a black box function which removes the index is used:

     i.save <- tempfile()
     
     for( i in 3:4 ) {
     
       save(i, file = i.save)
        
       cat("\n\nOuter loop index i:", i, "\n")
       
       # Black box removes 'i'
       {
          '...'
          rm(i)
          '...'
       }  
       
       cat("\nDoes 'i' exist?:",  exists('i'), "\n")   # 'i' might only be changed not deleted 
       
       load(i.save)  
       cat("\n'i' index loaded from backup:", i, "\n")
       '...'
    }
     
    file.remove(i.save)
    

So without the extra information lines, there is only 3 or 4 extra lines of code needed:


    i.save <- tempfile() # 1
     
     for( i in 3:4 ) {
     
       save(i, file = i.save) # 2
       
       'Black box function run'
       
       load(i.save) # 3
       '...'
    }
     
    file.remove(i.save) # 4 (optionally)
    





