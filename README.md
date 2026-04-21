# Labreport03.c
This project is a simple C program that reverses the digits of a given integer using a loop. The program takes an input number from the user and outputs the reversed form of that number.  It demonstrates basic concepts of C programming such as loops, arithmetic operations, and user input/output.

Implementation (C Code)
#include <stdio.h>

int main() {
    int num, reversed = 0, remainder;

    printf("Enter a number: ");
    scanf("%d", &num);

    while (num != 0) {
        remainder = num % 10;
        reversed = reversed * 10 + remainder;
        num = num / 10;
    }

    printf("Reversed number = %d\n", reversed);

    return 0;
}
