## Aim
To write a Java Program to check whether a number is palindrome

## Algorithm

1.Start the Program.

2.Declare variables num, reverse and remainder.

3.Assign a number to num.

4.Store the original number in another variable.

5.Use a loop to reverse the number.

6.Compare the reversed number with the original number.

7.If both are equal, print "Palindrome Number".

8.Otherwise print "Not Palindrome Number".

9.Stop the program.

## Program

```java
class Palindrome{
      public static void main(String args[]) {
           int num=121,reverse=0,remainder;
           int original=num;
           while(num!=0){
                remainder=num%10;
                reverse=reverse *10 + remainder;
                num=num/10;
          }
          if(original == reverse)
                System.out.println("Palindrome Number");
          else
                System.out.println("Not Palindrome Number");
          }
}
```

## Output
Palindrome Number