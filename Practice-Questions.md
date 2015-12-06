**Question 1: Programming **
Complete the following function.
This function is passed an integer (value), an array (data), the size of the array (size) and 3 integer pointers (above,below,and equal).  It will count the number of values in the array that are higher than value, lower than value and equal to value and pass those values back through the pointers above, below and equal respectively.

Sample main:  This is just an example showing how the function could be used.  It is not the only way that it may be used, your program must work to spec and not just on the data below.
<pre>
int main(void){
   int small,big,same;
   int array[10]={1,2,3,4,5,6,9,10,8,7};
   aboveBelow(5,array,10,&small,&big,&same);
   printf("small is %d, big is %d, same is %d\n",small,big,same);
}
</pre>

above main program, along with your aboveBelow () function will result in the following output:
small is 4, big is 5, same is 1
<pre>
void aboveBelow(int value, int data[],int size, int* above, int* below, int* equal){














}
</pre>