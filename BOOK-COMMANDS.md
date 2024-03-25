Type these in a Book&Quill in game and right click it on the Mirage projector to apply the following

# GENERAL BOOK COMMANDS:
### * files:[frame1,frame2,...]
specify which nbt file to project. Exclude the `.nbt` at the end of your file
### * activeLow:true/false
if true, the Mirage Projector is active when the redstone signal at the bottom face is low.
	

# GRID POSITIONING BOOK COMMANDS:
The following commands modify where the Minecraft structure is placed in the Mirage-Grid
### * move:[x,y,z] (int)
moves the structure by grid
### * mirror:NONE/FRONT_BACK/LEFT_RIGHT
mirrors the structure by grid
### * rotate:0/90/180/270
rotates the structure by grid

# POSE POSITIONING BOOK COMMANDS:
The following commands modify how the Mirage-Grid appears in the world
## POSE MOVE:
### * pMove:[x,y,z] (float)
moves the Mirage-Grid
## POSE SCALE:
### * pScale:[x,y,z] (float)
scales the Mirage-Grid
## POSE ROTATE:
### * pRotatePivot:[x,y,z] (float)
set the rotation pivot point in the Mirage-Grid
### * pRotate:\[x,y,z\] \(degrees) / [w,x,y,z] (float)
rotates the Mirage-Grid on the pivot point
## POSE SPIN:
### * pSpinPivot:[x,y,z] (float)
set the spin pivot point in the Mirage-Grid
### * pSpinAxis:[x,y,z] (float)
set what axis to spin the Mirage-Grid on
### * pSpinSpeed:degrees/sec (float)
set how fast the Mirage-Grid should spin
### * pSpinOffset:degrees (float)
set what degree the Mirage-Grid starts spinning

# FRAMES BOOK COMMAND:
If the Mirage Projector has multiple frames, using any of the grid/pose commands by themselves affect the whole list of mirage-frames.
Use the `frames` book command to modify each frame individually.
```
frames:{
0:{move:[x,y,z], rotate:90, ...},
1:{pMove:[x,y,z], ...},
2:{pRotatePivot:[x,y,z], pRotate:[w,x,y,z], ...},
...
}
```

# ANIMATION BOOK COMMANDS:
### * autoPlay:true/false
Defaults back to Manual Mode when set to false.
### * reverse:true/false
sets reverse mode
### * step:int
Specifies which mirage-frame to project by its index.
### * loop:true/false
Set `loop` to false to cycle thru the animation (mirage-frames) once. Reactivating the Mirage Projector resets the animation.
### * delay:float
In autoplay mode, set the delay by using the `delay` book command.