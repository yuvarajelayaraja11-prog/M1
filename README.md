
# EX-01-Datatypes-Operators
## AIM:
Write a C program to read 3 characters one by one and print the characters in a reverse order.

## ALGORITHM:
1.	Declare three character variables to store the input characters.
2.	Use the scanf function to read the characters one by one from the user.
3.	Print the characters in reverse order using the printf function.
4.	End the program.

## PROGRAM:
#include <stdio.h>

int main()
{
    char a, b, c;

    printf("Enter three characters: ");
    if (scanf(" %c %c %c", &a, &b, &c) != 3)
        return 1;

    printf("Reverse order = %c%c%c\n", c, b, a);

    return 0;
}

## OUTPUT:

Enter three characters: A B C
Reverse order = CBA















## RESULT:
Thus the program to read 3 characters one by one and print the characters in a reverse order has been executed successfully.


# EX-02- Conditional-Statements
## AIM:
Write a C program to read A values and check whether A is positive number or not.

# ALGORITHM:
1.	Declare a variable to store the input value A.
2.	Use the scanf function to read the value of A from the user.
3.	Check if the value of A is greater than zero.
4.	If A is greater than zero, print a message indicating that it's a positive number. 
5.	Otherwise, print a message indicating that it's not a positive number.
6.End the program.

# PROGRAM:
#include <stdio.h>

int main()
{
    int A;

    printf("Enter a number: ");
    scanf("%d", &A);

    if (A > 0)
        printf("A is a positive number\n");
    else
        printf("A is not a positive number\n");
		
    return 0;
}
# OUTPUT:


Enter a number: 10
A is a positive number
Enter a number: -5
A is not a positive number









# RESULT:
Thus the program to read A values and check whether A is positive number or not has been executed successfully.
 
 
 


# EX-03- Operators-Expressions
## AIM:
Write a program to find minimum between two fraction numbers using conditional operator or ternary operator.

## ALGORITHM:
1.	Declare variables to store the two fraction numbers and the result.
2.	Use the printf function to prompt the user to enter the first fraction number (numerator and denominator separately).
3.	Use the scanf function to read the numerator and denominator of the first fraction.
4.	Repeat steps 2 and 3 to get the second fraction from the user.
5.	Calculate the decimal values of both fractions by dividing the numerators by the denominators.
6.	Use the conditional (ternary) operator to compare the decimal values and store the minimum value in the result variable.
7.	Print the minimum value.

## PROGRAM:
#include <stdio.h>

int main()
{
    float a, b, min;

    printf("Enter two fractional numbers: ");
    scanf("%f %f", &a, &b);

    min = (a < b) ? a : b;

    printf("Minimum = %.2f\n", min);

    return 0;
}

## OUTPUT:


Enter two fractional numbers: 5.25 3.50
Minimum = 3.50






## RESULT:
Thus the program to find minimum between two fraction numbers using conditional operator or ternary operator has been executed successfully.




# EX-04- Using Conditional Statements

## AIM:
Write a C program to check whether the input value is equal to 1 using simple if statement

## ALGORITHM:
1.	Declare a variable to store the input value.
2.	Use the scanf function to read the input value from the user.
3.	Use an if statement to check if the input value is equal to 1.
4.	If the condition in the if statement is true, print a message indicating that the input value is equal to 1.
5.	Otherwise, print a message indicating that it's not equal to 1.
6.	End the program.

## PROGRAM:
#include <stdio.h>

int main()
{
    int a;

    printf("Enter a value: ");
    if (scanf("%d", &a) != 1)
        return 1;

    if (a == 1)
    {
        printf("The value is equal to 1\n");
    }

    return 0;
}
## OUTPUT:

Enter a value: 1
The value is equal to 1







	

## RESULT:
Thus the program to check whether the input value is equal to 1 using simple if statement has been executed successfully



# EX-05- Calculating Total, Percentage, And Division Using Conditional Statements 
## AIM:
To write a C program that reads marks of three subjects, calculates the total and percentage, and then determines the division (First, Second, Pass, or Fail) based on the percentage and minimum marks criteria.
## ALGORITHM:
1.	Start
2.	Declare integer variables m1, m2, m3 for marks, and float variables tot, per.
3.	Input the marks for three subjects.
4.	Calculate total marks: tot = m1 + m2 + m3
5.	Calculate percentage: per = tot / 3
6.	Display total and percentage.
7.	Check if all marks are greater than or equal to 40:
8.	If yes:
a.	If percentage >= 60: Print “Division = First”
b.	Else if percentage >= 48: Print “Division = Second”
c.	Else if percentage >= 36: Print “Division = Pass”
9.	Else: Print “Division = Fail”
10.	End
## PROGRAM:
#include <stdio.h>

int main()
{
    float m1, m2, m3, total, percentage;

    printf("Enter marks in three subjects: ");
    if (scanf("%f %f %f", &m1, &m2, &m3) != 3)
        return 1;

    if (!(m1 >= 0 && m1 <= 100 &&
          m2 >= 0 && m2 <= 100 &&
          m3 >= 0 && m3 <= 100))
    {
        printf("Invalid marks\n");
        return 1;
    }

    total = m1 + m2 + m3;
    percentage = (total / 300) * 100;

    printf("Total = %.2f / 300\n", total);
    printf("Percentage = %.2f%%\n", percentage);

    if (m1 < 33 || m2 < 33 || m3 < 33)
        printf("Fail\n");
    else if (percentage >= 60)
        printf("First Division\n");
    else if (percentage >= 45)
        printf("Second Division\n");
    else if (percentage >= 33)
        printf("Pass Division\n");
    else
        printf("Fail\n");

    return 0;
}
## OUTPUT:
Enter marks in three subjects: 70 65 75
Total = 210.00 / 300
Percentage = 70.00%
First Division
## RESULT:
The program successfully takes three subject marks, calculates the total and percentage, and correctly determines the division based on predefined grading logic.

