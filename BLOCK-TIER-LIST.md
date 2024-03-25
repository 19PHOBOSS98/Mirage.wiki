![tier_list](https://github.com/19PHOBOSS98/Mirage/assets/37253663/91a366d3-3fab-4a4b-a281-e8c07087ae1e)

## D-Blocks With BlockEntities 
Any block with a UI, inventory or anything complicated like geckolib animations
you can google the list of vanilla blockEntities yourself
See, usually when the MProjector is done buffering
the list of blocks inside that mirage gets thrown away to save memory
but the mod doesnt do that if the mirage includes a blockEntity
some blockEntities would need context of the mirage-world they're in to work properly
Like how DecoBeacons need the mirage-world's terrain data each frame, etc

So if you need blockEntities in your complex mirage, 
I suggest putting them in their own separate MProjector
to let the other one conserve memory

## C-Entities 
like mobs,villagers and armor stands
To sum it up I had a hard time trying to get them to look right this far.
I'll spare you the details, just know it costs a lot to render entities especially with equipment

## S-simpleBlocks
The reason why the mod is so fast at rendering a lot of blocks is because it uses vertexBuffers. 
Rendering stuff using vertexBuffers is super fast.
simple blocks like grass,gold,stone basically blocks that dont have blockEntities or animations 
gets added to a list of vertexBuffers.
So if you want to project big mirages the simpler the blocks the better.

## S-Paintings
Paintings are entities but they get a pass because they don't break anything when they get added to the vertexBuffers.
...for some reason
I still don't get how entities are rendered in this game


## C-TranslucentBlocks
like stained glass, slime and honey blocks.
I would have them added to the vertexBuffer 
but then it would need to slow down to constantly update the vertexBuffer each frame 
for translucent blocks that have blocks inside them like slime and honey blocks to work.

## S-Clear Glass Blocks
apparently regular glass blocks don't count as "translucent"
They're rendered as "CutOut"
parts of their texture is only either colored or completely see thru
unlike translucent blocks that can be slightly colored and slightly see thru at the same time
They're in S tier cause they get added to the vertexBuffer