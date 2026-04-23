## &#x20;          labs 2





Q1. Write a program to print the sum of first n numbers.

package anudip;



import java.util.Scanner;



public class Sum

{



&#x09; public static void main(String\[] args)

&#x09; {



&#x09;	 Scanner sc = new Scanner(System.in);

&#x09;	 System.out.print("Enter Number: ");

&#x09;        int n = sc.nextInt();

&#x09;        int sum = 0;

&#x09;

&#x09;

&#x09;       for( int i=1;i<=n;i++)

&#x09;       {

&#x09;    sum = sum+i;

&#x09;       }

&#x09;    	   System.out.print("Sum ="+sum);

&#x09;       }

&#x09; }

&#x20;

output :- Enter Number: 23

Sum =276



Q2. Write a program to print the multiplication table of n.



package anudip;



import java.util.Scanner;



public class TableN {



&#x09; public static void main(String\[] args)

&#x09; {



&#x09;	 Scanner sc = new Scanner(System.in);

&#x09;	 System.out.print("Enter table: ");

&#x09;        int n = sc.nextInt();

&#x09;       int multiply = 1;

&#x09;

&#x09;

&#x09;       for( int i=1;i<=10;i++)

&#x09;       {

&#x09;    multiply = n\*i;

&#x09;

&#x09;    	   System.out.println(n+"\*" + i+ "=" +multiply);

}

}

}



output :- Enter table: 6

6\*1=6

6\*2=12

6\*3=18

6\*4=24

6\*5=30

6\*6=36

6\*7=42

6\*8=48

6\*9=54

6\*10=60



Q3. Write a program to print the reverse number of n.

Input : Hello		Output:olleH



package anudip;



import java.util.Scanner;



public class ReverseHello {

&#x09; public static void main(String\[] args) {



&#x09;        Scanner sc = new Scanner(System.in);

&#x09;        System.out.print("Enter string: ");

&#x09;        String str = sc.nextLine();



&#x09;        printReverse(str, str.length() - 1);

&#x09;    }



&#x09;    static void printReverse(String str, int index)

&#x09;    {



&#x09;        if (index < 0) return;



&#x09;        System.out.print(str.charAt(index));

&#x09;        printReverse(str, index - 1);

&#x09;    }

&#x09;}



output :-

Enter string: Hello

olleH



Q4. Write a program to print the factorial number of n.



package loops;



import java.util.Scanner;



public class Factorial {

&#x09; public static void main(String\[] args) {



&#x09;        Scanner sc = new Scanner(System.in);

&#x09;        System.out.println("Enter number :");

&#x09;        int n = sc.nextInt();

&#x09;	       int fact = 1;

&#x09;



&#x09;int n1 = 1;

&#x09;int fact1 = 1;



&#x09;for(int i = 1; i <= n; i++) {

&#x09;    fact \*= i;

&#x09;}



&#x09;System.out.println("Factorial = " + fact);

}

}



output:-

Enter number :

5

Factorial = 120



Q5. Write a program to print the Fibonacci series of n terms.

Example: 1 1 2 3 5 8 1…



package loops;



import java.util.Scanner;



public class Fibonacci {

&#x09; public static void main(String\[] args)

&#x09; {



&#x09;	 Scanner sc = new Scanner(System.in);

&#x09;	 System.out.print("Enter Number: ");

&#x09;        int n = sc.nextInt();

&#x09;int n1 = 6;

&#x09;int a = 1, b = 1;



&#x09;System.out.print(a + " " + b + " ");



&#x09;for(int i = 3; i <= n; i++)

&#x09;{

&#x09;    int c = a + b;

&#x09;    System.out.print(c + " ");

&#x09;    a = b;

&#x09;    b = c;

&#x09;}

}

}



output :-

Enter Number:

8

1 1 2 3 5 8 13 21



Q6. Find greatest common devisor of two numbers.

Example 12,18 -> output ->6



package loops;



import java.util.Scanner;



public class GreatestCommonDivisioner {

&#x09;public static void main(String\[] args)

&#x09; {

&#x20;Scanner sc = new Scanner(System.in);

&#x20;System.out.print("Enter Number: ");

&#x20;int n = sc.nextInt();

&#x09; int a = 12,  b = 18;



&#x09;while(b != 0) {

&#x09;    int temp = b;

&#x09;    b = a % b;

&#x09;    a = temp;

&#x09;}



&#x09;System.out.println("GCD = " + a);

}

}



output :-

Enter Number:  12 18

GCD = 6



Q7. Print the binary number of the given number.



&#x20;package loops;



import java.util.Scanner;



public class DecimalToBinary {

&#x09;public static void main(String\[] args)

&#x09; {

Scanner sc = new Scanner(System.in);

System.out.print("Enter Number: ");

int n  = sc.nextInt();

int n1 = 1;

String binary = "";



while(n > 0) {

&#x20;   binary = (n % 2) + binary;

&#x20;   n = n / 2;

}



System.out.println("Binary = " + binary);

}

}



output :-

Enter Number: 15

Binary = 1111



Q8. Write a program to print the frequency of digits in a number.

Example :  n=833982  ,   8->2, 3->2, 9->1, 2->1



package loops;



import java.util.Scanner;



public class FrequencyOfDigits {

&#x09;public static void main(String\[] args)

&#x09; {

Scanner sc = new Scanner(System.in);

System.out.print("Enter Number: ");

int n  = sc.nextInt();

int n1 =1;

int\[] freq = new int\[10];



while(n > 0) {

&#x20;   int digit = n % 10;

&#x20;   freq\[digit]++;

&#x20;   n /= 10;

}



for(int i = 0; i < 10; i++) {

&#x20;   if(freq\[i] > 0) {

&#x20;       System.out.println(i + " -> " + freq\[i]);

&#x20;   }

}

}

}



output :-

Enter Number: 665455321

1 -> 1

2 -> 1

3 -> 1

4 -> 1

5 -> 3

6 -> 2



Q9. Write a program to rotate a number clockwise. Input number of rotations from user.

Example

N=12345

After first rotation:  N=51234

After Second rotation : N=45123



package loops;



public class RotateClockwise {



&#x09;public static void main(String\[] args)

&#x09; {

int n = 12345;

int rotations = 2;



for(int i = 0; i < rotations; i++) {

&#x20;   int last = n % 10;

&#x20;   int remaining = n / 10;



&#x20;   int digits = (int)Math.log10(remaining) + 1;

&#x20;   n = last \* (int)Math.pow(10, digits) + remaining;

}



System.out.println("Rotated = " + n);

}

}

&#x20;

output :- Rotated = 45123



Q10. Write a program to find the automorphic number in the given number.

Example:

N=25-> 625

An automorphic number is a number whose square ends with the same digits as the number itself.  Like n=5 is an automorphic number because square of 5 ends with 5(25).



package loops;



import java.util.Scanner;



public class AutomorphicNumber {

&#x09;public static void main(String\[] args)

&#x09; {

Scanner sc = new Scanner(System.in);

System.out.print("Enter Number: ");

&#x20;  int n = sc.nextInt();

int n1 = 1;

int square = n \* n;



if(square % (int)Math.pow(10, String.valueOf(n).length()) == n) {

&#x20;   System.out.println("Automorphic number");

} else {

&#x20;   System.out.println("Not Automorphic");

}

}

}



output :-

Enter Number: 25

Automorphic number



Q11. Count trailing Zeros in a factorial number.

Example 5->120, output->1



package loops;



import java.util.Scanner;



public class TrailingZeros {

&#x09;public static void main(String\[] args)

&#x09; {

Scanner sc = new Scanner(System.in);

System.out.print("Enter Number: ");

int n = sc.nextInt();

int n1 = 1;

int count = 0;



for(int i = 5; i <= n; i \*= 5) {

&#x20;   count += n / i;

}



System.out.println("Trailing zeros = " + count);

}

}



output :-



Enter Number: 20

Trailing zeros = 4



Q12. Write a program to print Pascal’s Triangle:-

1

1 1

1 2 1

1 3 3 1



package loops;



public class PascalsTriangle {

&#x09;public static void main(String\[] args)

&#x09; {

int n = 4;



for(int i = 0; i < n; i++) {

&#x20;   int num = 1;

&#x20;   for(int j = 0; j <= i; j++) {

&#x20;       System.out.print(num + " ");

&#x20;       num = num \* (i - j) /(j+1);

&#x20;   }

&#x20;   System.out.println();

&#x20; }

}

}



output :-



1

1 1

1 2 1

1 3 3 1



Q13. Write a program to print diamond pattern:-



package loops;



public class DiamondPattern {

&#x09;public static void main(String\[] args)

&#x09; {

int n = 4;

for(int i = 1; i <= n; i++) {

&#x20;for(int j = i; j < n; j++) System.out.print(" ");

&#x20;for(int j = 1; j <= (2\*i-1); j++) System.out.print("\*");

&#x20;System.out.println();

}

for(int i = n-1; i >= 1; i--) {

&#x20;for(int j = n; j > i; j--) System.out.print(" ");

&#x20;for(int j = 1; j <= (2\*i-1); j++) System.out.print("\*");

&#x20;System.out.println();

}

&#x09; }

}



output :-



&#x20;  \*

&#x20; \*\*\*

&#x20;\*\*\*\*\*

\*\*\*\*\*\*\*

&#x20;\*\*\*\*\*

&#x20; \*\*\*

&#x20;  \*



Q14. Print Palindromic Pyramid
public class Pattern {

&#x20;   public static void main(String\[] args) {

&#x20;       int n = 4;



&#x20;       for(int i = 1; i <= n; i++) {

&#x20;           for(int j = 1; j <= i; j++) {

&#x20;               System.out.print(j);

&#x20;           }

&#x20;           for(int j = i - 1; j >= 1; j--) {

&#x20;               System.out.print(j);

&#x20;           }



&#x20;           System.out.println();

&#x20;       }

&#x20;   }

}



output:-

1

121

12321

1234321



Q15. Print Floyd’s Triangle



package loops;



public class FloydTriangle {

&#x09;public static void main(String\[] args)

&#x09; {



&#x09;int n = 4;

&#x09;int num = 1;



&#x09;for(int i = 1; i <= n; i++) {

&#x09;    for(int j = 1; j <= i; j++) {

&#x09;        System.out.print(num + " ");

&#x09;        num++;

&#x09;    }

&#x09;    System.out.println();

&#x09;}

}

}



output :-

1

2 3

4 5 6

7 8 9 10



Q16. Write a program to check whether a number is a spy number of not.

Example:

Sum of digits = Product of digits

Example: 1124 → (1+1+2+4 = 8) \& (1×1×2×4 = 8)



package loops;



import java.util.Scanner;



public class SpyNumber {

&#x09;public static void main(String\[] args)

&#x09; {

Scanner sc = new Scanner(System.in);

&#x20;System.out.print("Enter Number: ");

&#x20;  int n = sc.nextInt();

&#x09;int n1 = 1;

&#x09;int sum = 0, product = 1;



&#x09;while(n > 0) {

&#x09;    int digit = n % 10;

&#x09;    sum += digit;

&#x09;    product \*= digit;

&#x09;    n /= 10;

&#x09;}



&#x09;if(sum == product)

&#x09;    System.out.println("Spy Number");

&#x09;else

&#x09;    System.out.println("Not Spy Number");

}

}



output:-



Enter Number: 1124

Spy Number



Q17. Write a program to check whether a number contains duck zero or not.

Contains zero but not at the start

Example: 1023



package loops;



import java.util.Scanner;



public class DuckNumber {

&#x09;public static void main(String\[] args)

&#x09; {

Scanner sc = new Scanner(System.in);

System.out.print("Enter Number: ");

&#x20;  int n = sc.nextInt();

&#x09;int n1 = 1;

&#x09;boolean isDuck = false;



&#x09;while(n > 0) {

&#x09;    if(n % 10 == 0) {

&#x09;        isDuck = true;

&#x09;        break;

&#x09;    }

&#x09;    n /= 10;

&#x09;}



&#x09;if(isDuck)

&#x09;    System.out.println("Duck Number");

&#x09;else

&#x09;    System.out.println("Not Duck Number");

}

}



output :-

Enter Number: 1024

Duck Number



Q18. Write a program to check whether a number is Disarium number or not.

Sum of digits powered by position = number

Example: 135 → 1¹ + 3² + 5³ = 135



package loops;



import java.util.Scanner;



public class DisariumNumber {

&#x09;public static void main(String\[] args)

&#x09; {

Scanner sc = new Scanner(System.in);

System.out.print("Enter Number: ");

int n = sc.nextInt();

&#x09;int n1 = 1;

&#x09;int temp = n;

&#x09;int sum = 0;



&#x09;int length = String.valueOf(n).length();



&#x09;while(temp > 0) {

&#x09;    int digit = temp % 10;

&#x09;    sum += Math.pow(digit, length);

&#x09;    temp /= 10;

&#x09;    length--;

&#x09;}



&#x09;if(sum == n)

&#x09;    System.out.println("Disarium Number");

&#x09;else

&#x09;    System.out.println("Not Disarium");

}

}



output :-



Enter Number: 135

Disarium Number



Q19. Write a program to check whether a number is a circular prime or not.

Example: All rotations are prime

197 → 971, 719



public class CircularPrime {

&#x09;    // Prime check function

&#x09;	    static boolean isPrime(int num) {

&#x09;	        if (num < 2) return false;



&#x09;	        for (int i = 2; i <= Math.sqrt(num); i++) {

&#x09;	            if (num % i == 0)

&#x09;	                return false;

&#x09;	        }

&#x09;	        return true;

&#x09;	    }



&#x09;	    // Count digits

&#x09;	    static int countDigits(int n) {

&#x09;	        int count = 0;

&#x09;	        while (n > 0) {

&#x09;	            count++;

&#x09;	            n /= 10;

&#x09;	        }

&#x09;	        return count;

&#x09;	    }



&#x09;	    public static void main(String\[] args) {



&#x09;	        Scanner sc = new Scanner(System.in);

&#x09;	        System.out.println("Enter number :");

&#x09;	        int n = sc.nextInt();



&#x09;	        int n1 = 0;

&#x09;	        int digits = countDigits(n);



&#x09;	        int temp = n;

&#x09;	        boolean isCircularPrime = true;



&#x09;	        for (int i = 0; i < digits; i++) {



&#x09;	            if (!isPrime(temp)) {

&#x09;	                isCircularPrime = false;

&#x09;	                break;

&#x09;	            }



&#x09;	            // rotate number

&#x09;	            int last = temp % 10;

&#x09;	            int remaining = temp / 10;



&#x09;	            temp = last \* (int)Math.pow(10, digits - 1) + remaining;

&#x09;	        }



&#x09;	        if (isCircularPrime)

&#x09;	            System.out.println("Circular Prime");

&#x09;	        else

&#x09;	            System.out.println("Not Circular Prime");

&#x09;	    }

&#x09;	}



output:-

Enter number :

197

Circular Prime



Q20. Print following Pattern.

1       3       5

&#x20; 2   4   6

&#x20;    7       9





public class Pattern {

&#x09;public static void main(String\[] args)

&#x09;{

&#x09;          int odd = 1;   

&#x09;	        int even = 2;  

&#x09;	        int next = 7;  



&#x09;	        for(int j = 1; j <= 5; j++) {

&#x09;	            if(j % 2 != 0) {

&#x09;	                System.out.print(odd + " ");

&#x09;	                odd += 2;

&#x09;	            } else {

&#x09;	                System.out.print("  ");

&#x09;	            }

&#x09;	        }



&#x09;	        System.out.println();



&#x09;	        for(int j = 1; j <= 5; j++) {

&#x09;	            if(j % 2 == 0) {

&#x09;	                System.out.print(even + " ");

&#x09;	                even += 2;

&#x09;	            } else {

&#x09;	                System.out.print("  ");

&#x09;	            }

&#x09;	        }



&#x09;	        System.out.println();



&#x09;	        for(int j = 1; j <= 5; j++) {

&#x09;	            if(j % 2 != 0) {

&#x09;	                System.out.print(next + " ");

&#x09;	                next++;

&#x09;	            } else {

&#x09;	                System.out.print("  ");

&#x09;	            }

&#x09;	        }

&#x09;	    }

}



output :-



1   3   5 

&#x20; 2   4   

7   8   9 



Q21. Write a program to move all zeros to end

package loops;



public class RmovezeroestoENd {

&#x09;public static void main(String\[] args)

&#x09;{

&#x09;	

&#x09;	        int n = 1020304;

&#x09;		        int temp = n;



&#x09;		        int result = 0;

&#x09;		        int zeroCount = 0;



&#x09;		        while(temp > 0) {

&#x09;		            int digit = temp % 10;



&#x09;		            if(digit == 0) {

&#x09;		                zeroCount++;

&#x09;		            } else {

&#x09;		                result = result \* 10 + digit;

&#x09;		            }



&#x09;		            temp /= 10;

&#x09;		        }



&#x09;		        int finalNum = 0;

&#x09;		        while(result > 0) {

&#x09;		            int digit = result % 10;

&#x09;		            finalNum = finalNum \* 10 + digit;

&#x09;		            result /= 10;

&#x09;		        }



&#x09;		      

&#x09;		        while(zeroCount > 0) {

&#x09;		            finalNum = finalNum \* 10;

&#x09;		            zeroCount--;

&#x09;		        }



&#x09;		        System.out.println(finalNum);

&#x09;		    }

&#x09;		



}



output:-

1234000



Q22. Write a program to find the duplicate digit in a number.



package loops;



import java.util.Scanner;



public class FindDuplicateNumber {

&#x20;public static void main(String\[] args) {

&#x09; Scanner sc = new Scanner(System.in);

&#x09; System.out.print("Enter Number: ");

&#x09;    int n = sc.nextInt();

&#x09;        int n1 = 1;

&#x09;        int temp = n;



&#x09;        int\[] freq = new int\[10];



&#x09;        while (temp > 0) {

&#x09;            int digit = temp % 10;

&#x09;            freq\[digit]++;

&#x09;            temp /= 10;

&#x09;        }



&#x09;        boolean found = false;



&#x09;        for (int i = 0; i < 10; i++) {

&#x09;            if (freq\[i] > 1) {

&#x09;                System.out.println("Duplicate digit: " + i);

&#x09;                found = true;

&#x09;            }

&#x09;        }



&#x09;        if (!found) {

&#x09;            System.out.println("No duplicate digits");

&#x09;        }

&#x09;    }

&#x09;

&#x09;	    }

output :- 

Enter Number: 122345

Duplicate digit: 2





Q23. Write a program to create a mini bank system for single user.

These options should be visible to choose from: -

1\. Deposit

2\. Withdraw

3\. Check Balance

4\. Exit



package loops;



import java.util.Scanner;

&#x20;

public class Bank {



&#x09;    public static void main(String\[] args) {



&#x09;        Scanner sc = new Scanner(System.in);

&#x09;        double balance = 10000; 

&#x09;        int choice;



&#x09;        do {

&#x09;            System.out.println("\\n1. Deposit");

&#x09;            System.out.println("2. Withdraw");

&#x09;            System.out.println("3. Check Balance");

&#x09;            System.out.println("4. Exit");



&#x09;            System.out.print("Enter choice: ");

&#x09;            choice = sc.nextInt();



&#x09;            switch (choice) {



&#x09;                case 1:

&#x09;                    System.out.print("Enter deposit amount: ");

&#x09;                    double deposit = sc.nextDouble();

&#x09;                    balance += deposit;

&#x09;                    System.out.println("Deposit successful");

&#x09;                    break;



&#x09;                case 2:

&#x09;                    System.out.print("Enter withdrawal amount: ");

&#x09;                    double withdraw = sc.nextDouble();



&#x09;                    if (withdraw <= balance) {

&#x09;                        balance -= withdraw;

&#x09;                        System.out.println("Withdraw successful");

&#x09;                    } else {

&#x09;                        System.out.println("Insufficient balance");

&#x09;                    }

&#x09;                    break;



&#x09;                case 3:

&#x09;                    System.out.println("Balance: " + balance);

&#x09;                    break;



&#x09;                case 4:

&#x09;                    System.out.println("Thank you!");

&#x09;                    break;



&#x09;                default:

&#x09;                    System.out.println("Invalid choice");

&#x09;            }



&#x09;        } while (choice != 4);



&#x09;        sc.close();

&#x09;    }

&#x09;}



output :-





1\. Deposit

2\. Withdraw

3\. Check Balance

4\. Exit

Enter choice: 2

Enter withdrawal amount: 10000

Withdraw successful



1\. Deposit

2\. Withdraw

3\. Check Balance

4\. Exit

Enter choice: 1

Enter deposit amount: 50000

Deposit successful



1\. Deposit

2\. Withdraw

3\. Check Balance

4\. Exit

Enter choice: 3

Balance: 50000.0



1\. Deposit

2\. Withdraw

3\. Check Balance

4\. Exit

Enter choice: 4

Thank you!







Q24. Write a program to input a month and year number and print all its days:-

February 2024

Sun Mon Tue Wed Thu Fri Sat

&#x20;                	         1     2    3

&#x20; 4      5      6       7      8     9  10

&#x20;11    12   13    14    15   16  17

&#x20;18    19   20    21    22   23  24

&#x20;25    26   27    28    29



package loops;



import java.util.Scanner;



public class Calendar {



&#x09;    public static void main(String\[] args) {



&#x09;    	        Scanner sc = new Scanner(System.in);



&#x09;    	        System.out.print("Enter year: ");

&#x09;    	        int year = sc.nextInt();



&#x09;    	        System.out.print("Enter month (1-12): ");

&#x09;    	        int month = sc.nextInt();



&#x09;    	       

&#x09;    	        int\[] days = {31,28,31,30,31,30,31,31,30,31,30,31};



&#x09;    	     

&#x09;    	        if ((year % 400 == 0) || (year % 4 == 0 \&\& year % 100 != 0)) {

&#x09;    	            days\[1] = 29;

&#x09;    	        }



&#x09;    	        int m = month;

&#x09;    	        int y = year;



&#x09;    	        if (m < 3) {

&#x09;    	            m += 12;

&#x09;    	            y--;

&#x09;    	        }



&#x09;    	        int k = y % 100;

&#x09;    	        int j = y / 100;



&#x09;    	        int h = (1 + (13\*(m + 1))/5 + k + k/4 + j/4 + 5\*j) % 7;



&#x09;    	        int startDay = (h + 6) % 7;



&#x09;    	        System.out.println("\\nCalendar:");

&#x09;    	        System.out.println("Sun Mon Tue Wed Thu Fri Sat");



&#x09;    	        // Space

&#x09;    	        for (int i = 0; i < startDay; i++) {

&#x09;    	            System.out.print("    ");

&#x09;    	        }



&#x09;    	        // Print days

&#x09;    	        for (int i = 1; i <= days\[month - 1]; i++) {

&#x09;    	            System.out.printf("%-4d", i);



&#x09;    	            if ((i + startDay) % 7 == 0) {

&#x09;    	                System.out.println();

&#x09;    	            }

&#x09;    	        }

&#x09;    	    }

&#x09;    	}

&#x09;

output :- 



Enter year: 2023

Enter month (1-12): 11



Calendar:

Sun Mon Tue Wed Thu Fri Sat

&#x20;           1   2   3   4   

5   6   7   8   9   10  11  

12  13  14  15  16  17  18  

19  20  21  22  23  24  25  

26  27  28  29  30 





Q25. Print following patterns:-

package loops;



public class KindsofPattern {



&#x20;   public static void main(String\[] args) {

&#x20;       int n = 5;



&#x20;       System.out.println("--- 1. Row Repeat (1, 22, 333...) ---");

&#x20;       pattern1(n);



&#x20;       System.out.println("\\n--- 2. Column Repeat (1, 12, 123...) ---");

&#x20;       pattern2(n);



&#x20;       System.out.println("\\n--- 3. Continuous Numbers (Floyd's) ---");

&#x20;       pattern3(n);



&#x20;       System.out.println("\\n--- 4. Inverted (12345, 1234...) ---");

&#x20;       pattern4(n);



&#x20;       System.out.println("\\n--- 5. Right-Aligned (Spaces first) ---");

&#x20;       pattern5(n);



&#x20;       System.out.println("\\n--- 6. Reverse Pyramid (54321, 4321...) ---");

&#x20;       pattern6(n);



&#x20;       System.out.println("\\n--- 7. Palindromic Diamond (1, 121, 12321...) ---");

&#x20;       pattern7(n);



&#x20;       System.out.println("\\n--- 8. Border Diamond (5-4-3-2-1 center) ---");

&#x20;       pattern8(n);

&#x20;       

&#x20;       System.out.println("\\n--- 9. Reverse Right-Aligned (5, 54, 543...) ---");

&#x20;       pattern9(n);

&#x20;   }



&#x20;   // 1. Same number row-wise

&#x20;   static void pattern1(int n) {

&#x20;       for (int i = 1; i <= n; i++) {

&#x20;           for (int j = 1; j <= i; j++) System.out.print(i);

&#x20;           System.out.println();

&#x20;       }

&#x20;   }



&#x20;   // 2. Different numbers row-wise

&#x20;   static void pattern2(int n) {

&#x20;       for (int i = 1; i <= n; i++) {

&#x20;           for (int j = 1; j <= i; j++) System.out.print(j);

&#x20;           System.out.println();

&#x20;       }

&#x20;   }



&#x20;   // 3. Floyd's Triangle

&#x20;   static void pattern3(int n) {

&#x20;       int val = 1;

&#x20;       for (int i = 1; i <= n; i++) {

&#x20;           for (int j = 1; j <= i; j++) System.out.print(val++ + " ");

&#x20;           System.out.println();

&#x20;       }

&#x20;   }



&#x20;   // 4. Inverted Triangle

&#x20;   static void pattern4(int n) {

&#x20;       for (int i = n; i >= 1; i--) {

&#x20;           for (int j = 1; j <= i; j++) System.out.print(j);

&#x20;           System.out.println();

&#x20;       }

&#x20;   }



&#x20;   // 5. Right Aligned

&#x20;   static void pattern5(int n) {

&#x20;       for (int i = 1; i <= n; i++) {

&#x20;           for (int j = 1; j <= n - i; j++) System.out.print(" ");

&#x20;           for (int j = 1; j <= i; j++) System.out.print(j);

&#x20;           System.out.println();

&#x20;       }

&#x20;   }



&#x20;   // 6. Reverse Numbers (54321)

&#x20;   static void pattern6(int n) {

&#x20;       for (int i = n; i >= 1; i--) {

&#x20;           for (int j = i; j >= 1; j--) System.out.print(j);

&#x20;           System.out.println();

&#x20;       }

&#x20;   }



&#x20;   // 7. Full Palindrome Diamond

&#x20;   static void pattern7(int n) {

&#x20;       for (int i = 1; i <= n \* 2 - 1; i++) {

&#x20;           int rows = i > n ? 2 \* n - i : i;

&#x20;           for (int j = 1; j <= n - rows; j++) System.out.print(" ");

&#x20;           for (int j = 1; j <= rows; j++) System.out.print(j);

&#x20;           for (int j = rows - 1; j >= 1; j--) System.out.print(j);

&#x20;           System.out.println();

&#x20;       }

&#x20;   }



&#x20;   // 8. Boundary Diamond (Bottom Middle logic)

&#x20;   static void pattern8(int n) {

&#x20;       for (int i = n; i >= 1; i--) {

&#x20;           for (int j = 1; j < i; j++) System.out.print(" ");

&#x20;           for (int j = n; j >= i; j--) System.out.print(j);

&#x20;           for (int j = i + 1; j <= n; j++) System.out.print(j);

&#x20;           System.out.println();

&#x20;       }

&#x20;   }

&#x20;   

&#x20;   // 9. Right-Aligned Reverse

&#x20;   static void pattern9(int n) {

&#x20;       for (int i = 1; i <= n; i++) {

&#x20;           for (int j = 1; j <= n - i; j++) System.out.print(" ");

&#x20;           for (int j = n; j > n - i; j--) System.out.print(j);

&#x20;           System.out.println();

&#x20;       }

&#x20;   }

}



output:-

\--- 1. Row Repeat (1, 22, 333...) ---

1

22

333

4444

55555



\--- 2. Column Repeat (1, 12, 123...) ---

1

12

123

1234

12345



\--- 3. Continuous Numbers (Floyd's) ---

1 

2 3 

4 5 6 

7 8 9 10 

11 12 13 14 15 



\--- 4. Inverted (12345, 1234...) ---

12345

1234

123

12

1



\--- 5. Right-Aligned (Spaces first) ---

&#x20;   1

&#x20;  12

&#x20; 123

&#x20;1234

12345



\--- 6. Reverse Pyramid (54321, 4321...) ---

54321

4321

321

21

1



\--- 7. Palindromic Diamond (1, 121, 12321...) ---

&#x20;   1

&#x20;  121

&#x20; 12321

&#x20;1234321

123454321

&#x20;1234321

&#x20; 12321

&#x20;  121

&#x20;   1



\--- 8. Border Diamond (5-4-3-2-1 center) ---

&#x20;   5

&#x20;  545

&#x20; 54345

&#x20;5432345

543212345



\--- 9. Reverse Right-Aligned (5, 54, 543...) ---

&#x20;   5

&#x20;  54

&#x20; 543

&#x20;5432

54321

