# The World

First thing we do is to create and prepare a **Dynamic World** which consists of the following steps:

1- build a **broadphase**: ```btDbvtBroadphase()```

2- set up **configuration**: ```btDefaultCollisionConfiguration()```

3- set up a **dispatcher** by using the previously setup configuration: ```btDefaultCollisionConfiguration(collisionConfiguration)```

4- create the object of actual physics solver: ```btSequentialImpulseConstraintSolver```

Next we create some **collision shapes**. Then we cast the collision shapes upon the some **rigid bodies**. The final step is to step the simulation using ```dynamicWorld.stepSimulation(timeStep,maxSubStep,fixedTimeStep)``` routine.

# Rigid bodies:

Rigid bodies are the objects that move in the simulation (or in the world). <br>
Rigid bodies are divided into:

* dynamic rigid bodies: that move in the simulation
* static rigid bodies: that are static in the simulation

Dynamic rigid bodies should have **collision shape**, mass, and inertia so their shape cannot be something like a plane or a static triangle mesh. 

Static rigid bodies do not need the mass and inertia so they can have a collision shape like a plane or a static triangle mesh.

### Rigid body is dynamic if and only if mass is non zero, otherwise it is static  ###

# Collision shapes:

Collision shapes don't have a world position, they are attached to collision objects or rigid bodies. Having fewer collision shapes help with saving the memory.

Some collision shapes, such as a plane shape or static triangle mesh don't have a finite volume or an inertia tensor, so they should only be used with static rigid bodies. In order to define a large amount of **static environment**  we use ```btBvhTriangleMeshShape``` and maybe ```btHeightfieldTerrainShape```

## Dynamic primitive shapes ##
There are some primitive collision shapes that have specialized collision algorithms that are very fast:

* **btSphereShape**: A very fast and simple shape.
* **btBoxShape**: A cuboid shape, the length in each dimension can be chosen arbitrarily.
* **btCylinderShape**: A cylinder much like the box shape.
* **btCapsuleShape**
* **btConeShape**: A cone pointing along the given axis with the point at (0,0,0)
* **btMultiSphereShape**

## Mesh collision shapes ##
* **btConvexHullShape**: good for creating arbitrary shape dynamic objects
* **btConvexTriangleMeshShape**: good for creating arbitrary shape dynamic objects
* **btBvhTriangleMeshShape**: A static mesh that is comprised of arbitrary triangles. These can have many triangles and still be fast because of the internal hierarchal implementation. Don't be afraid to batch static scenery geometry together to reduce the work in the Broadphase. Building the initial tree can take some time. If this becomes a problem the tree can be serialised to disk in advance and loaded quickly with btOptimizedBvh::deSerializeInPlace, see Demos/ConcaveDemo/ConcavePhysicsDemo.cpp
* **btHeightfieldTerrainShape**: A static mesh that is optimised for and described by the surface of a height map.
* **btStaticPlaneShape**: A static plane that is solid to infinity on one side. Several of these can be used to confine a convex space in a manner that completely prevents tunneling to the outside. The plane itself is specified with a normal and distance as is standard in mathematics.