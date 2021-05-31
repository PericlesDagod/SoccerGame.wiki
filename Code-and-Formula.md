* [Finishing](https://github.com/PericlesDagod/SoccerGame/wiki/Code-and-Formula#finishing)
* [Kick Power](https://github.com/PericlesDagod/SoccerGame/wiki/Code-and-Formula#kick-power)
* [Acceleration](https://github.com/PericlesDagod/SoccerGame/wiki/Code-and-Formula#acceleration)
* [Speed](https://github.com/PericlesDagod/SoccerGame/wiki/Code-and-Formula#speed)
* [Passing](https://github.com/PericlesDagod/SoccerGame/wiki/Code-and-Formula#passing)
* [Defense](https://github.com/PericlesDagod/SoccerGame/wiki/Code-and-Formula#defense)
* [Physical](https://github.com/PericlesDagod/SoccerGame/wiki/Code-and-Formula#physical)

# Code and Formula
### Finishing
  ``` lua
if shortRangeShoot() or haveLongRangeShooting() then 
  Max = GoalSize*0.2

  Finish = (Finishing-40)/60 ) * Max
  Ball.Y = Ball.Y +- Finish ( When shoot is going to miss ) 
  Ball.Zacc = Power - (Finishing/10)
end
```
if GoalSize=320, 50 to 100 Finishing's Stat Equals:
* Finishing: 10 ~ 64

### Kick Power
  ``` lua
KP = 25 + (Kick Power/2)
```
50 to 100 Kick Power's Stat Equals:
* Kick Power: 50 ~ 75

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

### Defense
``` Defense = (Defensive Awareness + Ball Winning + Aggression)/3 ```
  ``` lua
MaxTackleTime = 0.7; MaxSlideTime = 1.5;

Def = 0.5+( (100-Defense) /200)
TackleTime = Def*MaxTackleTime; SlideTime =  Def*MaxSlideTime;
```
50 to 100 Defense's Stat Equals:
* TackleTime: 0.525 ~ 0.35
* SlideTime: 1.125 ~ 0.75

### Physical
``` lua
Max = 12

PlayerMass = ( (Physical*1.5-50) / 100) * Max
InnerCircleRadius = PlayerMass
```
50 ~ 100 Physical's Stat Equals:
* Weight and Inner Circle Radius: 3 ~ 12

# Stats Data Base Source
* [Pes DB 2021](https://pesdb.net/pes2021)
* [Pes Master](https://www.pesmaster.com/pes-2021/)