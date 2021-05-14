## Source
[Pes Master](https://www.pesmaster.com/pes-2021/)

## Description
* [Finishing](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#finishing)
* [Physical](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#physical)
* [Acceleration](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#acceleration)
## Code and Formula used
* [Finishing](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#finishing-1)
* [Physical](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#physical-1)
* [Acceleration](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#acceleration-1)

# Brief description
### Finishing
  Not implemented
### Physical
  Indicates how much the player weight and how big is his inner circle
### Acceleration
Indicates how quickly the player is able to reach his top running speed

## Code and Formula
### Finishing
  Not implemented
### Physical
``` lua
-- Formula
Max = 12

PlayerMass = ( (Physical*1.5-50) / 100) * Max
InnerCircleRadius = PlayerMass
```
50 to 100 Physical's Stat Example:
* Weight and Inner Circle Radius: 3 ~ 12
### Acceleration
``` lua
-- Formula
Max = 1000

Acc = ( 0.5+(Acceleration/200) ) * Max
Player:ApplyForce( Acc )
```
50 to 100 Acceleration's Stat Example:
* Acceleration: 750 ~ 1000
