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
2. Why is F2 undefined, and how would you fix it?
3. When is ?? better than || ?
4. Which error name did JSON.parse produce for single-quoted text?
5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
