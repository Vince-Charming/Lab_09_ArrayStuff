# Lab 09: Array Stuff

Works with an array of 100 random integers.

Java coursework from my university programming class.

## Programs

- **`Lab_09_ArrayStuff`**: Fills an array with random values from 1 to 100 and prints them. Then it prints the sum and average, counts how many times a value you enter appears, finds the first position of another value (stopping the loop early), prints the minimum and maximum, and calls a static `getAverage` method.

## Run it

Needs a JDK (compiled and tested with JDK 25) and nothing else. From the repository root:

```bash
javac -d out src/*.java
java -cp out Lab_09_ArrayStuff
```

## Notes

- `SafeInput.java` is a reusable input-validation helper (`getNonZeroLenString`, `getInt`, `getDouble`, `getRangedInt`, `getRangedDouble`, `getYNConfirm`, `getRegExString`, `prettyHeader`). It was written in Lab 08 and is copied into the later labs that need it.
