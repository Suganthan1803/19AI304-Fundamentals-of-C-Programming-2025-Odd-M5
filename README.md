# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
## 9. Implementation of recursion.
## 10. Implementation of programs using pointer arithmetic.
# Ex.No:21
  Implement a C program to demonstrate call by value and call by reference by swapping two integers using separate functions.
# Date : 24/11/2026
# Aim:
 To implement a C program that illustrates the difference between call by value and call by reference by swapping two integer variables using two separate functions.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare two functions:
  - `swapv(int, int)` for swapping using call by value  
  - `swapr(int *, int *)` for swapping using call by reference
### Step 4: 
  In the `main()` function, declare two integer variables `a` and `b` and initialize them with values (e.g., 10 and 20).
### Step 5: 
  Print the values of `a` and `b` before calling `swapv()`.
### Step 6: 
  Call the function `swapv(a, b)` and print the values of `a` and `b` after the function call to show that call by value does not change the original values.
### Step 7: 
  Print the values of `a` and `b` before calling `swapr()`.
### Step 8: 
  Call the function `swapr(&a, &b)` using the addresses of `a` and `b`.
### Step 9: 
  Print the values of `a` and `b` after the `swapr()` function call to show that call by reference successfully swaps the original values.
### Step 10: 
  Inside `swapv(x, y)` function:
  - **Step 10.1:** Swap the values of `x` and `y` using a temporary variable.  
  - **Step 10.2:** Print the swapped values (formal parameters).
### Step 11: 
  Inside `swapr(*x, *y)` function:
  - **Step 11.1:** Swap the values pointed to by `x` and `y`.  
  - **Step 11.2:** Print the swapped values (affects actual parameters).
### Step 12: 
  Stop
# Program:
#include <stdio.h>

// Function prototypes
void swapv(int x, int y);
void swapr(int *x, int *y);

int main() {
    int a = 10, b = 20;

    // Demonstrate call by value
    printf("Before swapv(): a = %d, b = %d\n", a, b);
    swapv(a, b);
    printf("After swapv() in main(): a = %d, b = %d\n\n", a, b);

    // Demonstrate call by reference (via pointers)
    printf("Before swapr(): a = %d, b = %d\n", a, b);
    swapr(&a, &b);
    printf("After swapr() in main(): a = %d, b = %d\n", a, b);

    return 0;
}

// Call by value: swaps copies (formal parameters) only
void swapv(int x, int y) {
    int temp = x;
    x = y;
    y = temp;
    printf("Inside swapv() (swapped copies): x = %d, y = %d\n", x, y);
}

// Call by reference: swaps actual values via dereferenced pointers
void swapr(int *x, int *y) {
    int temp = *x;
    *x = *y;
    *y = temp;
    printf("Inside swapr() (swapped via pointers): *x = %d, *y = %d\n", *x, *y);
}
# Output:
<img width="600" height="272" alt="image" src="https://github.com/user-attachments/assets/335d80c5-cf6d-4bf2-b264-c70e11fcfe3c" />

# Result: 
  Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:22
  Implement a C program to generate the Fibonacci series using a recursive function. The program should accept a positive integer n and display the first n terms of the Fibonacci sequence.
# Date : 24/11/2026
# Aim:
  To implement a C program that uses a recursive function to generate and display the Fibonacci series for a given number of terms.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare a recursive function `fibo(int x)` that returns the Fibonacci number at position `x`.  
### Step 4:
  In the `main()` function, declare variables `n` and `i`.  
### Step 5:
  Prompt the user to enter a positive integer `n`.  
### Step 6:
  Read the value of `n`.  
### Step 7:
  Display a message indicating that the Fibonacci series of `n` terms will be printed.  
### Step 8:
  Use a `for` loop from `i = 0` to `i < n` to:  
  - **Step 8.1:** Call the recursive function `fibo(i)`  
  - **Step 8.2:** Print the returned Fibonacci value  
### Step 9:
 Define the recursive function `fibo(x)` as follows:  
 - **Step 9.1:** If `x == 0` or `x == 1`, return `x`.  
 - **Step 9.2:** Otherwise, return `fibo(x - 1) + fibo(x - 2)`.  
### Step 10:
  Stop
# Program:
#include <stdio.h>

// Recursive function to return the x-th Fibonacci number (0-indexed: 0, 1, 1, 2, 3, ...)
int fibo(int x) {
    if (x == 0 || x == 1) {
        return x;
    }
    return fibo(x - 1) + fibo(x - 2);
}

int main() {
    int n, i;

    // Prompt user for a positive integer
    printf("Enter the number of terms (n): ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Please enter a positive integer greater than 0.\n");
        return 0;
    }

    // Display the first n terms of the Fibonacci sequence
    printf("Fibonacci series of %d terms:\n", n);
    for (i = 0; i < n; i++) {
        printf("%d ", fibo(i));
    }
    printf("\n");

    return 0;
}
# Output:
<img width="401" height="152" alt="image" src="https://github.com/user-attachments/assets/6f29fdb4-eefe-4095-9012-b930cd5c6b41" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:23
   Implement a C program to demonstrate recursion by printing a sequence of even or odd numbers from a given lower limit to an upper limit, with each recursive call progressing by 2.
# Date : 24/11/2026
# Aim:
  To implement a C program that uses a recursive function to print even or odd numbers in a specified range based on the starting value provided by the user.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  Declare a recursive function `printEvenOdd(int cur, int limit)` to print numbers from `cur` to `limit` with a step of 2.
### Step 4:
  In the `main()` function, declare two integer variables: `lowerLimit` and `upperLimit`.
### Step 5:
  Prompt the user to enter the lower limit of the range.
### Step 6:
  Read and store the lower limit.
### Step 7:
  Prompt the user to enter the upper limit of the range.
### Step 8:
  Read and store the upper limit.
### Step 9:
  Display a message indicating that the even/odd numbers in the given range will be printed.
### Step 10:
  Call the recursive function `printEvenOdd(lowerLimit, upperLimit)`.
### Step 11:
  Inside the function `printEvenOdd(cur, limit)`:
  - **Step 11.1:** If `cur > limit`, terminate the recursion.  
  - **Step 11.2:** If `cur == limit`, print the value without a trailing comma.  
  - **Step 11.3:** Otherwise, print the current value followed by a comma.  
  - **Step 11.4:** Recursively call `printEvenOdd(cur + 2, limit)` to print the next number.
### Step 12:
  Stop
# Program:
#include <stdio.h>

// Recursive function to print numbers from cur to limit stepping by 2
void printEvenOdd(int cur, int limit) {
    // Base case: stop recursion when current value exceeds upper limit
    if (cur > limit) {
        return;
    }

    // Print without trailing comma if at upper limit, or if next step exceeds upper limit
    if (cur == limit || cur + 2 > limit) {
        printf("%d", cur);
    } else {
        printf("%d, ", cur);
    }

    // Progress by 2 in the next recursive call
    printEvenOdd(cur + 2, limit);
}

int main() {
    int lowerLimit, upperLimit;

    // Prompt user for lower and upper limits
    printf("Enter the lower limit: ");
    scanf("%d", &lowerLimit);

    printf("Enter the upper limit: ");
    scanf("%d", &upperLimit);

    if (lowerLimit > upperLimit) {
        printf("Lower limit must not exceed upper limit.\n");
        return 0;
    }

    // Display sequence starting from lowerLimit stepping by 2
    printf("Even/Odd numbers from %d to %d:\n", lowerLimit, upperLimit);
    printEvenOdd(lowerLimit, upperLimit);
    printf("\n");

    return 0;
}
# Output:
<img width="385" height="191" alt="image" src="https://github.com/user-attachments/assets/8bf2ee54-40f7-47df-91de-5422d183e1a2" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:24
   Implement a C program that dynamically allocates memory using calloc(), accepts integer inputs from the user, computes their sum, and prints the sum.
# Date : 24/11/2026
# Aim:
  To implement a C program that dynamically allocates memory for an array of integers using calloc(), accepts elements from the user, computes their sum, and displays the sum.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  a. Declare a pointer `ptr` to `int`.  
  b. Declare integers `n`, `i`, and `sum` (initialize `sum = 0`).
### Step 4:
  Read the integer `n` from the user (the number of integers to be stored).
### Step 5:
  Use the `calloc()` function to allocate memory for `n` integers:  
  `ptr = calloc(n, sizeof(int))`
### Step 6:
  If `ptr` is not `NULL`, continue to the next step; otherwise, memory allocation failed (the program exits).
### Step 7:
  For each `i` from `0` to `n - 1`:  
  a. Read an integer from the user.  
  b. Store it at memory location `ptr + i`.
### Step 8:
  For each `i` from `0` to `n - 1`:  
  a. Access the value stored at `ptr + i`.  
  b. Add it to `sum`.
### Step 9:
  Print the value of `sum`.
### Step 10:
  Call `free(ptr);` to release the memory allocated by `calloc()`.
### Step 11:
  Stop
# Program:
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *ptr;
    int n, i, sum = 0;

    // Read number of elements to allocate
    printf("Enter the number of elements: ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Please enter a positive number of elements.\n");
        return 1;
    }

    // Dynamically allocate memory for n integers and zero-initialize
    ptr = (int *)calloc((size_t)n, sizeof(int));

    // Check if memory allocation succeeded
    if (ptr == NULL) {
        printf("Memory allocation failed.\n");
        return 1;
    }

    // Accept integer inputs using pointer arithmetic
    printf("Enter %d integers:\n", n);
    for (i = 0; i < n; i++) {
        scanf("%d", ptr + i);
    }

    // Compute sum using pointer arithmetic
    for (i = 0; i < n; i++) {
        sum += *(ptr + i);
    }

    // Display the computed sum
    printf("Sum of the entered elements = %d\n", sum);

    // Release dynamically allocated memory
    free(ptr);
    ptr = NULL;

    return 0;
}
# Output:
<img width="491" height="207" alt="image" src="https://github.com/user-attachments/assets/64abcb75-962a-4755-a427-a815e59a1462" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:25
   Implement a C program that reads a set of integers into an array and displays the array elements using a user-defined function.
# Date : 24/11/2026
# Aim:
  To implement a C program that reads integers into an array and displays the elements using a user-defined function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  Declare the function prototype: `void displayArray(int *arr, int size);`
### Step 4:
  In the `main()` function, declare an integer array of size 5 and a loop variable.
### Step 5:
  Prompt the user to enter the required number of integers.
### Step 6:
  Read the integers from the user and store them in the array using a loop.
### Step 7:
  Call the `displayArray` function, passing the array and its size as arguments.
### Step 8:
  Define the function `displayArray(int *arr, int size)` to print the array elements:  
  - Loop through the array using either pointer arithmetic (`*(arr + i)`) or array indexing (`arr[i]`).  
  - Print each element.
### Step 9:
  Return to the `main()` function after displaying the array.
### Step 10:
  Stop
# Program:
#include <stdio.h>

#define SIZE 5

// Function prototype
void displayArray(int *arr, int size);

int main() {
    int arr[SIZE];
    int i;

    // Prompt user to enter integers into the array
    printf("Enter %d integers:\n", SIZE);
    for (i = 0; i < SIZE; i++) {
        scanf("%d", &arr[i]);
    }

    // Display array elements using user-defined function
    displayArray(arr, SIZE);

    return 0;
}

// Function definition using pointer arithmetic to display array elements
void displayArray(int *arr, int size) {
    int i;
    printf("Array elements:\n");
    for (i = 0; i < size; i++) {
        printf("%d ", *(arr + i));
    }
    printf("\n");
}
# Output:
<img width="225" height="207" alt="image" src="https://github.com/user-attachments/assets/4737d660-3e18-46d2-bea2-6a42f830ce54" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
