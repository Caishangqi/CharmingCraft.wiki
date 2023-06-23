> 每个玩家都有一个玩家控制器，它是类的实例对象，一旦你加入游戏就会分配一个游戏控制器，你将分配给玩家这个实例对象直到他离开游戏或者加载地图。控制器可以分配给棋子(Pawn)这个棋子可以是汽车也可以是其他可操控对象。

# Controller.h
The shared base for AI and Players not visually represented in the world (level)
- Has **ControlRotation** (for camera use etc.), separate from Pawn's Rotation.
## PlayerController.h

- One per player persists for the entire session (or until the level changes).
- **possess** Pawn and forwards input from the player.
- Pawn can **die** and be destroyed while PlayerController persists.


## AIController.h
- one per AI, holds the **logic** that controls the Pawn.