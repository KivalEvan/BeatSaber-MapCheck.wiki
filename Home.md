# Beat Saber Map Check Wiki
## Introduction
Beat Saber Map Check is a tool & statistic for Beat Saber beatmap as an extensive overview of the map and to identify mapping error. It is aimed to minimise error before modding & release.  
  
For more information regarding mapping, visit [BSMG Wiki Mapping](https://bsmg.wiki/mapping/) and [ScoreSaber Ranking Criteria](https://scoresaber.com/criteria).

## How To Use
### Launching The App
As this is a web-based application, you can visit the [github.io page](https://kivalevan.github.io/BeatSaber-MapCheck/) OR download the source file and run `index.html` locally on any supported browser.  

#### Option Parameter
Insert `?` at the end of URL and add following parameter, to add another parameter simply insert `&` after another.  
* `id=<beatsaver_id>` : download from BeatSaver  
* `url=<link>` : download from URL  
* `tools=true` : automatically opens up tools on startup
* `noimage=true` : disable image loading to speed up process  
* `noaudio=true` : disable audio loading to speed up process  
* `nostats=true` : disable stats if that somehow bothers you  
  
### Uploading Map
To get started, upload the map using the input given on the top page. Alternatively, enter the map zip link or BeatSaver ID in the respective field to download the map.  
  
I recommend uploading the zip file from local as it is more reliable.  
Do not upload the zip file to BeatSaver or anywhere public for the sole purpose to use this tool!  
  
### Using Tools
Once the map is loaded, the tool is then available to be used which is located inside a collapsible menu. For a typical case scenario, the default settings work for most maps but it is recommended to change or enable any of the variables to fit the need.  
  
To apply changes to update output, click on any of the apply changes buttons.  

## Tools
### Effective BPM (swing) Threshold
By definition from [ScoreSaber Ranking Criteria](https://scoresaber.com/criteria), the speed at which one hand is making a 1/2 precision movement relative to the BPM.  
The effective BPM is defined as the distance from the last note to the next note of the same colour.  
The effective BPM (swing) is defined as the distance from the last swing to the next swing of the same colour.  

### Acceptable Beat Precision
Validate note beat precision, useful to spot drifted timing that is otherwise unspottable.  
**Note:** this may be fine for the map that contains plenty of high precision placement (such as vocal timing).  

### Hitbox Staircase
Hitbox issue where the note is in the follow-through path of an opposite colour note with no sufficient time to clear swing (at least 15ms or 100BPM 1/4 beat precision); does not count for the same snap.  
  
Example:  
![Hitbox Staircase 1](https://user-images.githubusercontent.com/5645391/108734632-9f07be00-756a-11eb-9ab4-e8109c281641.jpg)
![Hitbox Staircase 2](https://user-images.githubusercontent.com/5645391/108734638-a038eb00-756a-11eb-97d2-cd4f5f3243b3.jpg)

### Slow Slider
Simply put, look for a slider that has a considerably slow swing, higher min speed allow for a slower swing.  

### Inline Sharp Angle
Look for any inline note that contains big rotation changes from the previous cut direction.  

### Shrado Angle
As requested by Shrado, look for this specific angle.  
  
Example:  
![Shrado Angle](https://user-images.githubusercontent.com/5645391/108734665-a5963580-756a-11eb-8ea4-8f72ffa36173.jpg)

### Speed Pause
Look for pauses in the stream of notes. Need image  

### Double-directional
Works similarly like MM double-directional check.  
It will attempt to reset if there's a bomb given a certain position.  
For dot note, it will attempt to predict direction given previously known direction (only flips direction).  

### Vision block
Works similarly like MM vision block check.  

#### Diff Specific
Based on difficulty HJD and opinionated time value, uses HJD if it's lower than said value.  
* `Expert+` : 100ms - 500ms  
* `Expert` : 100ms - 625ms  
* `Hard` : 80ms - 750ms  
* `Normal` : 50ms - 1000ms  
* `Easy` : 25ms - 1200ms  

#### Time Specific
Based on manually set min and max time.  

### Others
#### Jump distance
Jump distance check is calculated with the following equation:  
High: `18 * (1/1.07)^x + 18`  
Low: `-(18 / (x + 1)) + 18`  
where x = NJS  
  
I'm open to feedback to change for more sensible equations.  

## Stats
im a statsman  
### General
NJS/Offset  
HJD  
JD  
Reaction Time  
Max Score  
Effective BPM  
Slider Speed  
NPS  
SPS  
### Notes
Note  
Bomb  
Note Placement  
### Obstacles
Interactive  
Crouch  
### Events
Lighting  
Chroma  
Rotation  
  
![0-end remop](https://user-images.githubusercontent.com/5645391/108732464-8f877580-7568-11eb-84f4-278ce96a3f99.png)