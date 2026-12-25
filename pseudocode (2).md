# Pseudocode – Find Maximum Value in an Array

```text
BEGIN

    INPUT array = [a1, a2, ..., an]

    VAR max = array[0]
    LET i = 1

    WHILE i < array.length DO

        IF max < array[i] THEN
            max = array[i]
        END IF

        i = i + 1

    END WHILE

    DISPLAY max

END
```

## Description

- `max` stores the largest value found so far. It is initialized with the first element.
- `i` starts at `1` because the first element is already stored in `max`.
- The `WHILE` loop checks each remaining element.
- If the current element is greater than `max`, `max` is updated.
- `i` increases by `1` on every iteration, ensuring the loop progresses and eventually stops.
- After the loop ends, `max` contains the largest value in the array.

**Assumption:** The input array contains at least one element.
