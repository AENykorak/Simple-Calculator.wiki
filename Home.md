# Welcome to the SEG2105_Assignment5 wiki!

# Use Cases
* User enters any number from 0-9
* User enters a number followed by a basic operator (+,-,*,/)
* User presses the additive inverse button (+/-)
* User enters a decimal 
* User presses equal (=)
* User presses clear (C)
* User rotates the phone
* User enters a special constant(π, e)
* User enters a number followed by a special operator (X^2,10^X, 1/X, √X, X!, LN, LOG)
* User enters a number followed by a special operator (X^Y, MOD)


# Test Cases
## Divide By 0
### Method 1 - Using Division
* Input any number into the calculator
* Input the division operation into the calculator
* Input the number 0 into the calculator
* Input the equal operation into the calculator
* Screen 2 is cleared and screen 1 shows error "Cannot Divide By 0"
### Method 2 - Multiplicative Inverse
* Input 0 into the calculator
* Input the multiplicative inverse operation into the calculator (1/X)
* Screen 2 is cleared and screen 1 shows error "Cannot Divide By 0"
## Mod 0
* Input any number into the calculator
* Input the modulo operation into the calculator (MOD)
* Input 0 into the calculator
* Input the equal operation into the calculator
* Screen 2 is cleared and screen 1 shows error "Mod 0 Undefined"
## Natural Logarithm Less Than Or Equal To 0
* Input any number 0 or less into the calculator
* Input the natural logarithm operation into the calculator (LN)
* Screen 2 is cleared and screen 1 shows error "Ln 0 or less is Undefined"
## Logarithm Base 10 Less Than Or Equal To 0
* Input any number 0 or less into the calculator
* Input the logarithm base 10 operation into the calculator (LOG)
* Screen 2 is cleared and screen 1 shows error "Log 0 or less is Undefined"
## Root of Negative Numbers
* Input any number less than 0 into the calculator
* Input the square root operation into the calculator (√X)
* Screen 2 is cleared and screen 1 shows error "Invalid Input. Root of negative number DNE."
## Double Decimal
* Input any number into the calculator
* Input a decimal into the calculator (.)
* Input any number into the calculator
* Attempt to input a decimal into the calculator
* A second decimal does not appear
* Note - This test can be performed without the first input, or by using the special constants (π, e)
## Large Factorial Overflow
* Input any number into the calculator
* Enter the factorial operator into the calculator
* The factorial operator functions for any input less than 47
* For any input greater than 47 screen 2 is cleared and screen 1 shows error "Number too large. Overflow."