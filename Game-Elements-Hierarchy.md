Sample Scene
> Main Camera

Nothing Special here Yet.
> Directional Light

Nothing Special here Yet.

> Environment

EnvironmentalCollections holds a list of tops in the game and a refernce to the Bowl game object.
EnvironmentalVariables holds just a Vector3 for the gravity of the arena.

> BowlArena

DuplicateAround script is a way of adding colliders to all the individual pieces that make up the bowl arena.  I didn't want to have to hand place them all.  Piece Count is how many of the below contained "BowlChunk" items are required to make a 360 degree circle.  Piece to Rotate is the "BowlChunk" that will get instantiated the above number of times.

> > Bowl
> > > WallColliders

All instantiated "BowlChunks" are placed in this folder for organization.  They are the collider ground for areana.
> > > > BowlChunk
> > > Cork

Cork plugs the hole in the bottom.  It can contain scripts like "TopsGravityWell" and "AccelerateCollingTop"  These scripts are under Project | FeatureScripts.  Likely to add "RejectionForce" to this as well soon.
> > > > Cylinder
> > Player1Top

First of two tops.  Useful settings when selected are RigidBody mass, Spin script has "Initial Torque" parameter that controls the starting spin torque placed on the top.  "Engine Torque" parameter is applied ever update.  This needs to be changed to not depend on framerate.  Use time delta property.


2 Box colliders here can have their sizes altered to increase likely hood of colliding although currently set to match height of model.  
> > Player2Top



