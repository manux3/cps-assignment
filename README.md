# Palindrome Word & Phrase Checker

## 1. Project Description
This is a simple C program that checks whether a given word or phrase is a palindrome or not.

A palindrome is a word or phrase that reads the same forward and backward. The program ignores spaces and uppercase/lowercase differences while checking.

## 2. Features
- Accepts multiple words and phrases from the user.
- Converts uppercase letters into lowercase.
- Removes spaces before checking.
- Checks whether each word or phrase is a palindrome.
- Displays PALINDROME or NOT PALINDROME.
- Displays the total number of palindromes.
- Handles single-character and empty strings.

## 3. Concepts Used
- C Programming
- Arrays
- Strings
- Loops
- Conditional Statements
- String Functions
- Character Functions

## 4. How to Run the Program
1. Copy the C program into a file named `palindrome.c`.
2. Open a C compiler (GCC).
3. Compile the program using:

   `gcc palindrome.c -o palindrome`

4. Run the program using:

   `./palindrome`

## 5. Sample Input
```text
Enter number of strings: 3
Enter word or phrase 1: Madam
Enter word or phrase 2: Hello
Enter word or phrase 3: Nurses Run
```

## 6. Sample Output
```text
Madam : PALINDROME
Hello : NOT PALINDROME
Nurses Run : PALINDROME

Total Palindromes: 2
```

## 7. Conclusion
This project helps understand how arrays and strings work in C. It also demonstrates string manipulation and palindrome checking using loops and conditional statements.
