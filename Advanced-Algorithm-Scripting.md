## Validate US Telephone Numbers
* Return true if the passed string is a valid US phone number.
* The user may fill out the form field any way they choose as long as it is a valid US number. The following are examples of valid formats for US numbers (refer to the tests below for other variants):

>     555-555-5555
>     (555)555-5555
>     (555) 555-5555
>     555 555 5555
>     5555555555
>     1 555 555 5555

* For this challenge you will be presented with a string such as `800-692-7753` or `8oo-six427676;laskdjf`. 
* Your job is to validate or reject the US phone number based on any combination of the formats provided above. 
* The area code is required. 
* If the country code is provided, you must confirm that the country code is 1. 
* Return true if the string is a valid US phone number; otherwise return false.

![ValidateUS_TelephoneNumbers0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/ValidateUS_TelephoneNumbers0.PNG)

![ValidateUS_TelephoneNumbers1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/ValidateUS_TelephoneNumbers1.PNG)

## Symmetric Difference
* Create a function that takes two or more arrays and returns an array of the symmetric difference `(△ or ⊕)` of the provided arrays.
* Given two sets (for example set `A = {1, 2, 3}` and set `B = {2, 3, 4})`, the mathematical term "symmetric difference" of two sets is the set of elements which are in either of the two sets, but not in both `(A △ B = C = {1, 4})`. 
* For every additional symmetric difference you take (say on a set `D = {2, 3}`), you should get the set with elements which are in either of the two the sets but not both `(C △ D = {1, 4} △ {2, 3} = {1, 2, 3, 4})`.

![SymmetricDifference0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/SymmetricDifference0.PNG)
![SymmetricDifference1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/SymmetricDifference1.PNG)

## Exact Change
* Design a cash register drawer function checkCashRegister() that accepts purchase price as the first argument (price), payment as the second argument (cash), and cash-in-drawer (cid) as the third argument.
* cid is a 2D array listing available currency.
* Return the string "Insufficient Funds" if cash-in-drawer is less than the change due. Return the string "Closed" if cash-in-drawer is equal to the change due.
* Otherwise, return change in coin and bills, sorted in highest to lowest order.

![ExactChange0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/ExactChange0.PNG)
![ExactChange1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/ExactChange1.PNG)
![ExactChange2](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/ExactChange2.PNG)

## Inventory Update
* Compare and update the inventory stored in a 2D array against a second 2D array of a fresh delivery. 
* Update the current existing inventory item quantities (in arr1). 
* If an item cannot be found, add the new item and quantity into the inventory array. 
* The returned inventory array should be in alphabetical order by item.

![Inventory_Update0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/Inventory_Update0.PNG)

![Inventory_Update1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/Inventory_Update1.PNG)

## No repeats please
* Return the number of total permutations of the provided string that don't have repeated consecutive letters. Assume that all characters in the provided string are each unique.
* For example, aab should return 2 because it has 6 total permutations _(aab, aab, aba, aba, baa, baa)_, but only 2 of them _(aba and aba)_ don't have the same letter (in this case _a_) repeating.

![No_repeats_please0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/No_repeats_please0.PNG)
![No_repeats_please1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/No_repeats_please1.PNG)
![No_repeats_please2](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/No_repeats_please2.PNG)
![No_repeats_please3](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/No_repeats_please3.PNG)

## Friendly Date Ranges
* Convert a date range consisting of two dates formatted as `YYYY-MM-DD` into a more readable format.
* The friendly display should use month names instead of numbers and ordinal dates instead of cardinal (1st instead of 1).
* Do not display information that is redundant or that can be inferred by the user: if the date range ends in less than a year from when it begins, do not display the ending year.
* Additionally, if the date range begins in the current year (i.e. it is currently the year 2016) and ends within one year, the year should not be displayed at the beginning of the friendly range.
* If the range ends in the same month that it begins, do not display the ending year or month.
* Examples:

    `makeFriendlyDates(["2016-07-01", "2016-07-04"]) should return ["July 1st","4th"]`

    `makeFriendlyDates(["2016-07-01", "2018-07-04"]) should return ["July 1st, 2016", "July 4th, 2018"].`

![FriendlyDateRanges0](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/FriendlyDateRanges0.PNG)
![FriendlyDateRanges1](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/FriendlyDateRanges1.PNG)
![FriendlyDateRanges2](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/FriendlyDateRanges2.PNG)
![FriendlyDateRanges3](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/FriendlyDateRanges3.PNG)

## Make a Person
* Fill in the object constructor with the following methods below:

    `getFirstName()`
    `getLastName()`
    `getFullName()`
    `setFirstName(first)`
    `setLastName(last)`
    `setFullName(firstAndLast)`
* Run the tests to see the expected output for each method.
* The methods that take an argument must accept only one argument and it has to be a string.
* These methods must be the only available means of interacting with the object.

![Make_aPerson](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/Make_aPerson.PNG)

## Map the Debris
* Return a new array that transforms the element's average altitude into their orbital periods.
* The array will contain objects in the format `{name: 'name', avgAlt: avgAlt}`.
* You can read about orbital periods on wikipedia.
* The values should be rounded to the nearest whole number. The body being orbited is Earth.
* The radius of the earth is `6367.4447 kilometers`, and the GM value of earth is `398600.4418 km3s-2`.

![Map_theDebris](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/Map_theDebris.PNG)

## Pairwise
* Given an array arr, find element pairs whose sum equal the second argument arg and return the sum of their indices.
* If multiple pairs are possible that have the same numeric elements but different indices, return the smallest sum of indices. Once an element has been used, it cannot be reused to pair with another.
* For example `pairwise([7, 9, 11, 13, 15], 20) returns 6`. The pairs that sum to 20 are [7, 13] and [9, 11]. We can then write out the array with their indices and values.

    `Index	0	1	2	3	4`

    `Value	7	9	11	13	15`
* Below we'll take their corresponding indices and add them.

    `7 + 13 = 20 → Indices 0 + 3 = 3`

    `9 + 11 = 20 → Indices 1 + 2 = 3`

    `3 + 3 = 6 → Return 6`

![Pairwise](https://github.com/Luiko/Progress-in-FCC/blob/master/codeImages/Advanced/Pairwise.PNG)