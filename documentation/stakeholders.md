
# Stakeholder Identification

## Project Name: Student Management System

| No. | Stakeholder | Role and Responsibility |
|---|---|---|
| 1 | Administrator | Manages student records and user accounts. |
| 2 | Student | Registers, logs in and views personal information. |
| 3 | Teacher | Manages attendance and student marks. |
| 4 | Principal | Monitors academic activities and student reports. |
| 5 | Accountant | Manages student fees and payment records. |
| 6 | Parent | Views attendance and academic performance. |


#include <stdio.h>

int main() {
    int num1, num2, sum;

    // Ask the user for two numbers
    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    // Calculate the sum
    sum = num1 + num2;

    // Display the result
    printf("%d + %d = %d\n", num1, num2, sum);

    return 0;
}
