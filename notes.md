## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | flase | true |
| C5 | true | false |
| Order of D1 to D5 | D1, D2, D3, D4, D5 | D1, D2, D3, D5, D4 |

## Hoisting
playground.js:2 Uncaught ReferenceError: Cannot access 'isPass' before initialization
## this section
An arrow function does not have its own (this.) It inherits this from its surrounding scope so (this.label) does not refer to the broken object. A short method should be used instead so that this refers to the object.

## Objects and JSON (Task 2)

1. G2 and G3 look similar. Why did only G3 change the original object?

G2 created a separate copy using the spread operator, so changing the copy did not affect the original. G3 only created another reference to the same object, so the original value also changed.

2. Why is F2 undefined, and how would you fix it?

F2 is undefined because arrow functions do not have their own this. I would fix it by writing read as a normal object method.

3. When is ?? better than ||?

The nullish coalescing operator is better when zero or an empty string is a valid value. It only uses the default when the value is null or undefined.

4. Which error name did JSON.parse produce for single-quoted text?

It produced a SyntaxError because valid JSON requires double quotes around property names and strings.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?

JSON.stringify converts an object or array into text so it can be saved. JSON.parse converts that saved text back into JavaScript data.

## Validation

The ^ and $ symbols are important because they make sure the complete course code matches the required pattern. Without these anchors, JavaScript can accept a valid pattern even when extra characters are present before or after it.

## Storage and security

1. Why did the hostile record not appear?

The hostile record did not appear because it failed the validation checks when the application loaded the saved data. Only valid records were accepted.

2. Which two defences protected you?

The first defence was validating saved records before using them. The second defence was using textContent instead of innerHTML so that user input was displayed as text instead of being executed as HTML.

3. Why is validating on the client alone never enough?

Client-side validation can be bypassed or modified by users. A real application must also validate information on the server before trusting or saving it.

## Bug log (Task 7)

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | double(4) returned undefined | Arrow function had no return statement | Added return by using an expression body |
| 2 | Numbers were sorted incorrectly | Default sort compared numbers as text | Added numeric comparison |
| 3 | 50% was not counted as pass | Used > instead of >= | Changed to >= |
| 4 | Total calculation returned an incorrect result | Loop accessed one index beyond the array | Changed <= to < |
| 5 | Average of an empty array caused an error | reduce had no initial value | Added empty-array check and initial value 0 |
| 6 | Wrong record was kept | Used assignment instead of comparison | Used !== |
| 7 | Function did not return names | forEach returns undefined | Used map |
| 8 | Original object was modified | Copied the object reference | Used spread operator |
| 9 | Invalid JSON crashed the function | JSON.parse was not protected | Added try/catch |
| 10 | CIT3315 was accepted | Regex did not check the full string | Added ^ and $ |