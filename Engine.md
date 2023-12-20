Pyrr Engine is the game engine/runtime which is made extensible by [Waist](./Waist) and the [WebAssembly Component Model](https://component-model.bytecodealliance.org/).

- Issue label: [<kbd>Where: Engine</kbd>](https://github.com/CAD97/pyrr/labels/Where%3A%20Engine</kbd>)

# Overview

Pyrr is built on an attempt to marry the Entity-Component-System (ECS) model with the more traditional object and component model utilized by commercial engines like Unity or Unreal. ECS is a wonderful structure if all entity components are meaningful individually, with systems defining the behavior of and interaction between components of an entity. It's the ultimate way to build a data-driven simulation, but it doesn't line up with how designers want to think about the world.

In engine itself, Pyrr uses an ECS model very similar to [Bevy](https://bevyengine.org/)'s. But to gameplay components, Pyrr exposes an object inheritance based model with classes that bundle together components, behavior, even child objects. These two views onto the world combine to create a joint system which is both powerfully performant in the engine and wonderfully comfortable in gameplay scripting.