# BUGS:
## MenuController.vb:
•	Line 117: 

                   'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50)

•	Line 127: 

                   'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)

•	Line 140: 

                   'SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)

•	Line 173: 

                   'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)

•	Line 244: 

                  Case SETUP_MENU_EASY_BUTTON 
                     SetDifficulty(AIOption.Hard)

•	Line 247: 

                  Case SETUP_MENU_MEDIUM_BUTTON
                     SetDifficulty(AIOption.Hard)


## GameController.vb:
•	Line 84: 
    
                 'AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged

•	Line 96: 

                 'RemoveHandler _human.PlayerGrid.Changed, AddressOf GridChanged

## DeploymentController.vb:
•	Line 68: 

                  _currentDirection = Direction.LeftRight

*       Line 92:

                 row = Convert.ToInt32(Math.Floor((mouse.Y) / (CELL_HEIGHT + CELL_GAP)))

UtilityFunctions.vb:

•	Line 101: 

                  'SwinGame.FillRectangle(Color.Blue, left, top, width, height)

•	Line 121: 

                  'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP

# FIXME comment:
## MenuController.vb:
•	Line 116: 

                  'Clears the Screen to Black_

•	Line 126: 

                  'Clears the Screen to Black_

•	Line 139: 

                  'Clears the Screen to Black_
