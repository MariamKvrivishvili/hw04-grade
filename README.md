# hw04-grade

grade.js prints a grade, passed / not passed and a short message for a score from 0 to 100.

## Terminal output

```
mariam kvrivishvili hw04-grade % node grade.js
score: 87, grade: B, passed
Very good!
mariam kvrivishvili hw04-grade % node grade.js
score: 0, grade: F, not passed
Try again.
mariam kvrivishvili hw04-grade % node grade.js
score: 50, grade: F, not passed
Try again.
mariam kvrivishvili hw04-grade % node grade.js
score: 51, grade: E, passed
You passed, but study more.
mariam kvrivishvili hw04-grade % node grade.js
score: 91, grade: A, passed
Excellent work!
mariam kvrivishvili hw04-grade % node grade.js
score: 100, grade: A, passed
Excellent work!
```

## Tests

| Score | Expected | Program printed |
|------:|----------|-----------------|
| 0 | F, not passed | F, not passed |
| 50 | F, not passed | F, not passed |
| 51 | E, passed | E, passed |
| 91 | A, passed | A, passed |
| 100 | A, passed | A, passed |
