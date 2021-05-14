## Source
[Pes Master](https://www.pesmaster.com/pes-2021/)

## Index
* [Finishing](https://github.com/PericlesDagod/SoccerGame/wiki/Stats/_edit#finishing)
* [Physical](https://github.com/PericlesDagod/SoccerGame/wiki/Stats/_edit#physical)

## Player's stats
### Finishing
  Not implemented
### Physical
  Indicates how much the player weight and how big is his inner circle
``` lua
-- Formula
Max = 12

PlayerMass = ( (Physical*1.5-50) / 100) * Max
InnerCircleRadius = PlayerMass
```
50 to 100 Physical's Stat Example:
* Weight and Inner Circle Radius: 3 ~ 12