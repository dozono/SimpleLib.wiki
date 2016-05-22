# Introduction
Annotation Registry is one of the most basic part of this project.

It provides a simple way to register lots of things.

For me, The motivation of completion this module is my laziness.

I just feel tired to write something and then edit the code in Mod class or proxy class to register them.

To overcome that, I create this. 

This module located at 
    
    api.simplelib.registry


# The annotations
* ModComponent: this annotation could register Block and Item.*

    @ModComponent

    class TestBlock extends Block{/*cotent*/}

You can allocate a specific name for this block by filling the argument of ModComponent.

    @ModComponent(name = "test")

    class TestBlock extends Block{/*cotent*/}

In this case, its register name and unlocalized name will be "test".
Otherwise, if you not filling it, it will be "test_block".

We will use the getSimpleName() method, insert "_" before the upper letter, and make all the letter lower.

* ModHandler

This annotation is used to register the event handler -- the class using @SubscribeEvent to handle event.

    @ModHandler

    class TestHandler

    {

      @SubscribeEvent

      public void onPlayerTick(PlayerTickEvent event) {...}

    }

In this case, it will register this class to MinecraftForge.EVENT_BUS.
To trigger the target bus, fill the argument of it.

     @ModHandler({Type.Forge, Type.Terrain})

In this case, it will register to both MinecraftForge.EVENT_BUS and MinecraftForge.TERRAIN_GEN_BUS.

* Mod