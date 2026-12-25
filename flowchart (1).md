# Flowchart – Find Maximum Value in an Array

## Mermaid Flowchart

```mermaid
flowchart TD
    A([BEGIN]) --> B[/INPUT array = [a1, a2, ..., an]/]
    B --> C[ max = array[0] ]
    C --> D[ i = 1 ]
    D --> E{ i < array.length? }
    E -- No --> I[/DISPLAY max/]
    I --> J([END])
    E -- Yes --> F{ max < array[i]? }
    F -- Yes --> G[ max = array[i] ]
    F -- No --> H[ Keep max unchanged ]
    G --> K[ i = i + 1 ]
    H --> K
    K --> E
```

## Description

1. Input the array.
2. Initialize `max` with the first element of the array.
3. Set the index `i` to `1`.
4. Repeat while `i` is smaller than the array length:
   - Compare `array[i]` with `max`.
   - If `array[i]` is greater, update `max`.
   - Increase `i` by `1`.
5. Display `max` after every element has been checked.

**Output:** The largest value in the array.
