# Basic Algorithm Scripting
## 1. Reverse a String
* Reverse the provided string.
* You may need to turn the string into an array before you can reverse it.
* Your result must be a string.

![Reverse a String](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Reverse_aString.PNG)

## 2. Factorialize a Number
* Return the factorial of the provided integer.
* If the integer is represented with the letter n, a factorial is the product of all positive integers less than or equal to n.
* Factorials are often represented with the shorthand notation n!
* For example: 5! = 1 * 2 * 3 * 4 * 5 = 120

![Factorialize_aNumber](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Factorialize_aNumber.PNG)

## 3. Check for Palindromes
* Return true if the given string is a palindrome. Otherwise, return false.
* A palindrome is a word or sentence that's spelled the same way both forward and backward, ignoring punctuation, case, and spacing.
* Note
* You'll need to remove all non-alphanumeric characters (punctuation, spaces and symbols) and turn everything lower case in order to check for palindromes.
* We'll pass strings with varying formats, such as "racecar", "RaceCar", and "race CAR" among others.
* We'll also pass strings with special symbols, such as "2A3*3a2", "2A3  3a2", and "2_A3*3#A2".

![Check_forPalindromes](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Check_forPalindromes.PNG)

## 4. Find the Longest Word in a String
* Return the length of the longest word in the provided sentence.
* Your response should be a number.

![Find_theLongestWord_in_aString](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Find_theLongestWord_in_aString.PNG)

## 5. Title Case a Sentence
* Return the provided string with the first letter of each word capitalized. 
* Make sure the rest of the word is in lower case.
* For the purpose of this exercise, you should also capitalize connecting words like "the" and "of".

![TitleCase_aSentence](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/TitleCase_aSentence.PNG)

## 6. Return Largest Numbers in Arrays
* Return an array consisting of the largest number from each provided sub-array. For simplicity, the provided array will contain exactly 4 sub-arrays.
* Remember, you can iterate through an array with a simple for loop, and access each member with array syntax arr[i].

![Return_LargestNumbers_inArrays](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/ReturnLargestNumber_inArrays.PNG)

## 7. Confirm the Ending
* Check if a string (first argument, str) ends with the given target string (second argument, target).
* This challenge can be solved with the .endsWith() method, which was introduced in ES2015. But for the purpose of this challenge, we would like you to use one of the JavaScript substring methods instead.

![Confirm_theEnding](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Confirm_theEnding.PNG)

## 8. Repeat a string repeat a string
* Repeat a given string (first argument) num times (second argument). Return an empty string if num is not a positive number.

![Repeat_a_string_repeat_a_string](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Repeat_a_string_repeat_a_string.PNG)

## 9. Truncate a string
* Truncate a string (first argument) if it is longer than the given maximum string length (second argument). 
* Return the truncated string with a ... ending.
* Note that inserting the three dots to the end will add to the string length.
* However, if the given maximum string length num is less than or equal to 3, then the addition of the three dots does not add to the string length in determining the truncated string.

![Truncate_a_string](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Truncate_a_string.PNG)

## 10. Chunky Monkey
* Write a function that splits an array (first argument) into groups the length of size (second argument) and returns them as a two-dimensional array.

![ChunkyMonkey](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/ChunkyMonkey.PNG)

## 11. Slasher Flick
* Return the remaining elements of an array after chopping off n elements from the head.
* The head means the beginning of the array, or the zeroth index.

![Slasher_Flick](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Slasher_Flick.PNG)

## 12. Mutations
* Return true if the string in the first element of the array contains all of the letters of the string in the second element of the array.
* For example, ["hello", "Hello"], should return true because all of the letters in the second string are present in the first, ignoring case.
* The arguments ["hello", "hey"] should return false because the string "hello" does not contain a "y".
* Lastly, ["Alien", "line"], should return true because all of the letters in "line" are present in "Alien".

![Mutations](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Mutations.PNG)

## 13. Falsy Bouncer
* Remove all falsy values from an array.
* Falsy values in JavaScript are false, null, 0, "", undefined, and NaN.
* Remember to use Read-Search-Ask if you get stuck. Write your own code.Remove all falsy values from an array.
* Falsy values in JavaScript are false, null, 0, "", undefined, and NaN.
* Remember to use Read-Search-Ask if you get stuck. Write your own code.

![FalsyBouncer](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/FalsyBouncer.PNG)

## 14. Seek and Destroy
* You will be provided with an initial array (the first argument in the destroyer function), followed by one or more arguments. 
* Remove all elements from the initial array that are of the same value as these arguments.

![Seek_andDestroy](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Seek_andDestroy.PNG)

## 15. Where do I belong
* Return the lowest index at which a value (second argument) should be inserted into an array (first argument) once it has been sorted. The returned value should be a number.
* For example, getIndexToIns([1,2,3,4], 1.5) should return 1 because it is greater than 1 (index 0), but less than 2 (index 1).
* Likewise, getIndexToIns([20,3,5], 19) should return 2 because once the array has been sorted it will look like [3,5,20] and 19 is less than 20 (index 2) and greater than 5 (index 1).

![Where_doI_belong.PNG](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Where_doI_belong.PNG)

## 16. Caesars Cipher
* One of the simplest and most widely known ciphers is a Caesar cipher, also known as a shift cipher. In a shift cipher the meanings of the letters are shifted by some set amount.
* A common modern use is the ROT13 cipher, where the values of the letters are shifted by 13 places. Thus 'A' ↔ 'N','B' ↔  'O' and so on.
* Write a function which takes a ROT13 encoded string as input and returns a decoded string.
* All letters will be uppercase. Do not transform any non-alphabetic character (i.e. spaces, punctuation), but do pass them on.

![CaesarsCipher](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/CaesarsCipher.PNG)