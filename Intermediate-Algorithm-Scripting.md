## Sum All Numbers in a Range
* We'll pass you an array of two numbers. Return the sum of those two numbers and all numbers between them.
* The lowest number will not always come first.

![SumAllNumbers_in_aRange](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/SumAllNumbers_in_aRange.PNG)

## Diff Two Arrays
* Compare two arrays and return a new array with any items only found in one of the two given arrays, but not both. In other words, return the symmetric difference of the two arrays.

![DiffTwoArrays](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/DiffTwoArrays.PNG)

## Roman Numeral Converter
* Convert the given number into a roman numeral.
* All roman numerals answers should be provided in upper-case.

![RomanNumeralConverter](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/RomanNumeralConverter.PNG)

## Wherefore art thou
* Make a function that looks through an array of objects (first argument) and returns an array of all objects that have matching property and value pairs (second argument). 
* Each property and value pair of the source object has to be present in the object from the collection if it is to be included in the returned array.
* For example, if the first argument is `[{ first: "Romeo", last: "Montague" }, { first: "Mercutio", last: null }, { first: "Tybalt", last: "Capulet" }]`, and the second argument is `{ last: "Capulet" }`, then you must return the third object from the array (the first argument), because it contains the property and its value, that was passed on as the second argument.

![Wherefore_art_thou](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Wherefore_art_thou.PNG)

## Search and Replace
* Perform a search and replace on the sentence using the arguments provided and return the new sentence.
* First argument is the sentence to perform the search and replace on.
* Second argument is the word that you will be replacing (before).
* Third argument is what you will be replacing the second argument with (after).
* NOTE: Preserve the case of the original word when you are replacing it. For example if you mean to replace the word "Book" with the word "dog", it should be replaced as "Dog"

![Search_andReplace](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Search_andReplace.PNG)

## Pig Latin
* Translate the provided string to pig latin.
* Pig Latin takes the first consonant (or consonant cluster) of an English word, moves it to the end of the word and suffixes an "ay".
* If a word begins with a vowel you just add "way" to the end.
* Input strings are guaranteed to be English words in all lowercase.

![PigLatin](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/PigLatin.PNG)

## DNA Pairing
* The DNA strand is missing the pairing element. Take each character, get its pair, and return the results as a 2d array.
* Base pairs are a pair of AT and CG. Match the missing element to the provided character.
* Return the provided character as the first element in each array.
* For example, for the input GCG, `return [["G", "C"], ["C","G"],["G", "C"]]`
* The character and its pair are paired up in an array, and all the arrays are grouped into one encapsulating array.

![DNA_Pairing](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/DNA%20Pairing.PNG)

## Missing letters
* Find the missing letter in the passed letter range and return it.
* If all letters are present in the range, return undefined.

![Missing_letters0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Missing_letters0.PNG)
![Missing_letters1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Missing_letters1.PNG)

## Boo who
* Check if a value is classified as a boolean primitive. Return true or false.
* Boolean primitives are true and false.

![Boo_who](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Boo_who.PNG)

## Sorted Union
* Write a function that takes two or more arrays and returns a new array of unique values in the order of the original provided arrays.
* In other words, all values present from all arrays should be included in their original order, but with no duplicates in the final array.
* The unique numbers should be sorted by their original order, but the final array should not be sorted in numerical order.
* Check the assertion tests for examples.

![SortedUnion](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/SortedUnion.PNG)

## Convert HTML Entities
* Convert the characters &, <, >, " (double quote), and ' (apostrophe), in a string to their corresponding HTML entities.

![ConvertHTML_Entities](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/ConvertHTML_Entities.PNG)

## Spinal Tap Case
* Convert a string to spinal case. Spinal case is all-lowercase-words-joined-by-dashes.

![SpinalTapCase](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Spinal%20Tap%20Case.PNG)

## Sum All Odd Fibonacci Numbers
* Given a positive integer num, return the sum of all odd Fibonacci numbers that are less than or equal to num.
* The first two numbers in the Fibonacci sequence are 1 and 1. Every additional number in the sequence is the sum of the two previous numbers. The first six numbers of the Fibonacci sequence are 1, 1, 2, 3, 5 and 8.
* For example, `sumFibs(10)` should `return 10` because all odd Fibonacci numbers less than 10 are 1, 1, 3, and 5.

![SumAllOddFibonacciNumbers](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/SumAllOddFibonacciNumbers.PNG)

## Sum All Primes
* Sum all the prime numbers up to and including the provided number.
* A prime number is defined as a number greater than one and having only two divisors, one and itself. For example, 2 is a prime number because it's only divisible by one and two.
* The provided number may not be a prime.

![SumAllPrimes](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/SumAllPrimes.PNG)

## Smallest Common Multiple
* Find the smallest common multiple of the provided parameters that can be evenly divided by both, as well as by all sequential numbers in the range between these parameters.
* The range will be an array of two numbers that will not necessarily be in numerical order.
* e.g. for 1 and 3 - find the smallest common multiple of both 1 and 3 that is evenly divisible by all numbers between 1 and 3.

![SmallestCommonMultiple0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/SmallestCommonMultiple0.PNG)
![SmallestCommonMultiple1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/SmallestCommonMultiple1.PNG)
![SmallestCommonMultiple2](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/SmallestCommonMultiple2.PNG)

## Finders Keepers
* Create a function that looks through an array (first argument) and returns the first element in the array that passes a truth test (second argument).

![FindersKeepers](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/FindersKeepers.PNG)

## Drop it
* Drop the elements of an array (first argument), starting from the front, until the predicate (second argument) returns true.
* The second argument, func, is a function you'll use to test the first elements of the array to decide if you should drop it or not.
* Return the rest of the array, otherwise return an empty array.

![Drop_it](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Drop_it.PNG)

## Steamroller
* Flatten a nested array. You must account for varying levels of nesting.

![Steamroller](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Steamroller.PNG)

## Binary Agents
* Return an English translated sentence of the passed binary string.
* The binary string will be space separated.

![Binary_Agents0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Binary_Agents0.PNG)
![Binary_Agents1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Binary_Agents1.PNG)

## Everything Be True
* Check if the predicate (second argument) is truthy on all elements of a collection (first argument).
* Remember, you can access object properties through either dot notation or [] notation.

![EverythingBeTrue](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/EverythingBeTrue.PNG)

## Arguments Optional
* Create a function that sums two arguments together. If only one argument is provided, then return a function that expects one argument and returns the sum.
* For example, `addTogether(2, 3)` should `return 5`, and `addTogether(2)` should `return `a `function`.
* Calling this returned function with a single argument will then return the sum: `var sumTwoAnd = addTogether(2);  sumTwoAnd(3) returns 5`.
* If either argument isn't a valid number, return undefined.

![Arguments_Optional](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Intermediate/Arguments_Optional.PNG)