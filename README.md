# ACTIVITY 3
START
    SET largest ← first number in the list
    SET position ← 1
    SET index ← 1

    FOR each number in the list
        IF number > largest THEN
            SET largest ← number
            SET position ← index
        ENDIF
        INCREMENT index
    ENDFOR

    OUTPUT largest, position
END

# Create a simple flowchart illustrating your logic.
 ┌──────────────────┐
 │      Start        │
 └───────┬──────────┘
         ↓
 ┌──────────────────┐
 │ Set largest =     │
 │ first list value  │
 └───────┬──────────┘
         ↓
 ┌──────────────────┐
 │ For each number   │
 │ in the list       │
 └───────┬──────────┘
         ↓
 ┌──────────────────┐
 │ Is number >       │
 │ largest?          │
 └───┬────────┬─────┘
     │Yes     │No
     ↓        ↓
 ┌─────────────┐
 │ largest =    │
 │ number       │
 └──────┬──────┘
        ↓
 ┌──────────────────┐
 │ End of loop       │
 └───────┬──────────┘
         ↓
 ┌──────────────────┐
 │ Output largest    │
 └───────┬──────────┘
         ↓
 ┌──────────────────┐
 │       End         │
 └──────────────────┘
