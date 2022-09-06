## Effective BPM Threshold
> **ScoreSaber Ranking Criteria**

Checks for max acceptable effective BPM

By definition from [ScoreSaber Ranking Criteria](https://scoresaber.com/criteria), the speed at which one hand is making a 1/2 precision movement relative to the BPM.

### Regular
Defined as the distance from the last note to the next note of the same colour.

### Swing
Defined as the distance from the last swing to the next swing of the same colour.

## Acceptable Beat Precision
Validate note beat precision, useful to spot drifted timing that is otherwise imperceptible in editor.

**NOTE:** this may be fine for the map that contains plenty of high precision placement (such as vocal timing).  

## Parity Check

## Varying Swing Speed
> **ScoreSaber Ranking Criteria**

## Slow Slider
Simply put, look for a slider that has a considerably slow swing, higher min speed allow for a slower swing.

## Inline Sharp Angle
Look for any inline note that contains big rotation changes from the previous cut direction.  

## shrado Angle
Requested by Shrado, look for this specific angle.

Example:  
![Shrado Angle](https://user-images.githubusercontent.com/5645391/108734665-a5963580-756a-11eb-8ea4-8f72ffa36173.jpg)

## Speed Pause
Look for pauses in the stream of notes. Need image...

## Improper Arc

## Improper Chain

## Improper Window Snap

## Hitbox Staircase
> **ScoreSaber Ranking Criteria**

Hitbox issue where the note is in the follow-through path of an opposite colour note with no sufficient time to clear swing (at least 15ms or 100BPM 1/4 beat precision); does not count for the same snap.  
  
Example:  
![Hitbox Staircase 1](https://user-images.githubusercontent.com/5645391/108734632-9f07be00-756a-11eb-9ab4-e8109c281641.jpg)
![Hitbox Staircase 2](https://user-images.githubusercontent.com/5645391/108734638-a038eb00-756a-11eb-97d2-cd4f5f3243b3.jpg)

## Hitbox Reverse Staircase
> **ScoreSaber Ranking Criteria**

## Hitbox Inline
> **ScoreSaber Ranking Criteria**

## Hitbox Path

## Color Check

## Stacked Note

## Double-directional
Works similarly like MM double-directional check.

It will attempt to reset if there's a bomb given a certain position.

For dot note, it will attempt to predict direction given previously known direction (only flips direction).

## Vision Block
Works similarly like MM vision block check.

### Diff Specific
Based on difficulty HJD and opinionated time value, uses HJD if it's lower than said value.
```haskell
Expert+: 100ms - 500ms  
Expert: 100ms - 625ms  
Hard: 80ms - 750ms  
Normal: 50ms - 1000ms  
Easy: 25ms - 1200ms
```

### Time Specific
Based on manually set min and max time.