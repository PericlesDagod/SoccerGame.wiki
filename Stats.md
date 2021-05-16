## Description
* Finishing
* Physical
* Acceleration
* Speed
* Passing

## Code and Formula used
* [Finishing](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#finishing)
* [Physical](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#physical)
* [Acceleration](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#acceleration)
* [Speed](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#speed)
* [Passing](https://github.com/PericlesDagod/SoccerGame/wiki/Stats#passing)

# Brief description
* Finishing
> Not implemented
* Physical
> Indicates how much the player weight and how big is his inner circle
* Acceleration
> Indicates how quickly the player is able to reach his top running speed
* Speed
> Indicates player's top running speed
* Passing
> Not implemented

# Code and Formula
### Finishing
  ``` 
Not implemented
```

### Physical
``` lua
Max = 12

PlayerMass = ( (Physical*1.5-50) / 100) * Max
InnerCircleRadius = PlayerMass
```
50 ~ 100 Physical's Stat Equals:
* Weight and Inner Circle Radius: 3 ~ 12

### Acceleration
``` lua
Max = 1000

Acc = ( 0.5+(Acceleration/200) ) * Max
Player:ApplyForce( Acc )
```
50 to 100 Acceleration's Stat Equals:
* Acceleration: 750 ~ 1000

### Speed
``` lua
Max = 256

Spd = ( 0.5+(Speed/200) ) * Max
```
50 to 100 Speed's Stat Equals:
* Speed: 192 ~ 256

### Passing
  ``` 
Not implemented
```

# Stats Data Base Source
[Pes Master](https://www.pesmaster.com/pes-2021/)