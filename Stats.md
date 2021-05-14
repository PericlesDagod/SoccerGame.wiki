## Source
[Pes Master](https://www.pesmaster.com/pes-2021/)

## Index
* [Finishing](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#finishing)
* [Physical](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#physical)
* [Acceleration](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#acceleration)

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
### Acceleration
Indicates how quickly the player is able to reach his top running speed
``` lua
-- Formula
Max = 1000

Acc = ( 0.5+(Acceleration/200) ) * Max
Player:ApplyForce( Acc )
```
50 to 100 Acceleration's Stat Example:
* Acceleration: 750 ~ 1000
