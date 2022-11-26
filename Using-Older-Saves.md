# Intro
Depending on how old a save is will determine the difficulty of converting older saves to newer games. Some saves are as easy as changing a few values. Other require copying old data, nephelym and a few other data blocks, into a newer save game.

## Prerequisites
HxDen (free hex editor)

Save editor

## 0.765.4 -> 0.765.9
This requires the least amount of effort and can easily be completed with any hex editor. To migrate this save all that is need to do is change the game version from 0xf5 to 0x64. This should be located at 0x487. 
![image](https://user-images.githubusercontent.com/106033470/204076858-d597ad5e-bb9b-4569-b060-e5428e05199a.png)
