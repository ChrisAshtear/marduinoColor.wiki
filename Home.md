Notes:

marduino is still somewhat slow AND a bit too big, so I've been working on some optimizations.

for some reason ints are used a lot in this code, and i've been converting many to uint8. the tileMaps were also using ints, causing them to take up much more space than they should have.

In the process of adding enemies to the game, ive been genericizing the playerDraw/playerLogic code. There should be plenty of optimizations here.

