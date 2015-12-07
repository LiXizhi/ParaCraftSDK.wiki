# Paracraft Features
In short, Paracraft is a free and open source animation software. We stick to the philosophy that everything is made up of blocks. It is made simple enough for everyone (including kids) to create animated stories. It is also powerful enough to create full-fledged cross-platform application with [NPL].

Paracraft is written in C++ and NPL scripts. The low level graphics api and os functions are written in C++, which is a standalone computer game engine called ParaEngine.  Everything else is written in NPL scripting language. 

## Paracraft/NPL features
### Basic world building
* rich set of commands / UI to create worlds with blocks
* copy/paste/mirror/rotate/scale large number of selected blocks
* unlimited undo/redo operations
* 100+ buildin block types: cube, water, light, stairs, ...
* define your own block type: with a rich set of properties like color, texture, lighting, normal map, etc. 
* super large world with on-demand and async loading and light calculation
* unlimited render distance (not real time for far away blocks)
* advanced shader rendering: deferred shading, shadow, reflection, HDR, depth of view, etc. 
* fallback renderer supports even the oldest fixed function graphics card. 
* [via free plugin] open minecraft world: block conversions(a rough match) are done dynamically as you walk around the world.
* [via free plugin] save blocks to STL file for 3d printing
* color block allows you to create blocks with unlimited colors (pick any color you like).
* model block allows you to scale multiple blocks into a single block.
* drag and drop FBX file (maya/3dsmax) to the world.
* import/export from/to BMax(block max) file, which is the native file format used by Paracraft for both static and animated blocks.
* rich set of customizable texture packages to change the theme of the worlds. 
* world simulations: snow, rain, water, sky, fog, sun, etc. 
* special blocks: red-stone blocks, code block, command block, bone block, movie blocks, etc. 
* hundreds of build-in block templates to learn how a group of blocks can achieve powerful logics. 

### Character Making/Rigging/AI
* create character with blocks
* use bone block to define joints of character, so that they can be automatically rigged and animated later on. 
* turn your blocks into live characters
* bone blocks inside characters are automatically bound to their skin blocks, and recoginzed with default walking animations. 
* program your characters with items, commands or NPL script.
* Make detailed animations to each joint (see later sections). 

## ParaEngine/C++ features
