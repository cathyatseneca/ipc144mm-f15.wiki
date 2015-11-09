Q3:

* A: missing/wrong final calculate of cost -3
* B: unnecessary code that leads to logical error -3
* C: cannot redeclare parameters as local variables -1
* D: use of uninitialized variable/constants as if they had the correct values stored in them -3
* E: one category of fares not correctly handled -2 per category
* F: Function does not ask for anything to be printed, so printing anything is wrong.  -3 
* G: Function gets data through parameters.  Reading data from user is wrong -3
* H: Severe syntax error  -1
* I: cannot declare variable that is same name as function
* J: No loop is needed as you are multiplying by number of cash trips. -2
* K: need to add to variable to increase value stored.  Cannot just use =. -1
* L: need && (and) not || (or) -1 each time
* M: need || (or) not && (and) -1 each time
* N: Variable is being used wrong semantically.  This is not a logical error or a syntactic error.  program "works".  However, your code changes the meaning of your variable (what is this storage suppose to store) part way which is generally not a good practice.  
* O: Write a FUNCTION, not a program.  Writing an entire program when only a function is asked for does not meet specifications and is wrong. -1


Q4: 

* A: number of guesses not tallied wrongly or not at all -1
* B: prompt and read must be repeated in loop in order for loop to not be infinite -2
* C: not necessary to check if guess == value after loop because if it wasn't, your code would never get out of the loop, so statement is always true. 
* D: must intiailize number of tries -1
* E: If you declare a variable within a loop, the variable is valid only while in the loop.  After the loop, the variable is no longer in scope
* F: assignment operator, variable on left takes on vale of variable on right.  It is not correct to flip it. -1
* G: A return in a loop will terminate the function.  In this case the main function (the entire program) will end as soon as that statement is hit -2
* H: A loop is needed in order to continue guesses, your code will execute only once.  This is a big bug. -5
* I: Logical error -3
* J: Use a while() not a for() as the controls for the loop isn't done by counting.  
* K: loop control error -3
* L: major syntax error -2
* M: if/else needed to check if guess is above or below the number.  This is a major logical error -5
