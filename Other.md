## Invalid Object
Checks for object validity based on vanilla or modded difficulty given map info.

## Outside Playable Object
Checks for object placed outside of playable audio range.

## Hot Start
Checks for any interactive object (notes, bombs, obstacles) within the first 1.5s. This is to ensure players get enough time to react to first initial interactive object due to variation in loading time.

## NJS Check
Do sanity check on NJS and offset per difficulty.

### NJS
Warns unnecessarily high or low NJS.

### Jump distance
Jump distance check is calculated with the following equation:  
```haskell
High: 18 * (1/1.07)^x + 18
Low: -(18 / (x + 1)) + 18
where x = NJS
```

I'm open to feedback to change for more sensible equations.

### Offset
Warns unnecessary low offset beyond supported by base game.

### Reaction time
Warns base map reaction time less than 420ms.

## Difficulty Label
> **ScoreSaber Ranking Criteria**

Checks for difficulty label character length (max of 30 characters).

Does not check for profanity or any filtering.