Just a note question marks at the end of a data type means the property can be nullable.
***
###Game
- Id:int
- NumberOfTurns:int
- LastMoveMade:DateTime
- WinningColor:Byte     //(1==Black,-1==White)
- BoardStates:Board[]

***
###Board _//This class represents snapshots of the board_
- GameId:Int            //This value will reference back to the Game table.
- TurnNumber:Int        //This value should be incrementing with each snapshot
- BoardState:String(32) //This should come out to 256 bits of data
- MoveMadeByColor:Byte  //(1==Black,-1==White)
- MoveMadeAt:DateTime


