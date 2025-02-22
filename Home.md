Welcome to the SimpleBuffSystem wiki!

# How to  run example project .

 1.  Buy plugins "Simple Buff System", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "SimpleBuffSystem" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "SimpleBuffSystem" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/c71ed094-501d-4885-ab15-52fa47c7e188)

# How to add and apply buff data.

1. Add one buff data. 

for example : reduce health attribute set.

![image](https://github.com/user-attachments/assets/6c270160-5d08-4e28-86a3-8dbf06c20b5c)

add GameplayEffect : "GE_ReduceHp_10100"

![image](https://github.com/user-attachments/assets/fd2cffb8-ccd3-4f66-9d30-32bbfbcb0ea0)

health attribute reduced by 10.

2. apply buff

2.1 Add buffid to the hitter on dynamic hit

![image](https://github.com/user-attachments/assets/4b0e79fe-67b5-4e9e-9929-e5b6875a0929)

2.2 Character buffManager buff Call function

![image](https://github.com/user-attachments/assets/223ff9a6-0b5a-41c6-b489-10b4eb6d5a06)

# Blueprint Description

* Assets: Character,Animation,Material
* Blueprints: PlayerCharacter, GameMode , GameplayAbility, Animation Montage
* Config: Character,Buff
* Input : Input Actions
* Map: Test Map

[Youtube](https://youtu.be/Z2Ogaw_aoO0)