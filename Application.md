Setup is done? Initial LibGDX game window is starting up? Great job! :)

Now let's focus on the fun part. First we will look into the [app](https://github.com/libktx/ktx/blob/master/app/README.md) extension from LibKTX.

The starting point of the tutorial will be the [plain-kotlin branch](https://github.com/Quillraven/SimpleKtxGame/tree/plain-kotlin) that is simply containing the [Kotlin code](https://gist.github.com/dksmiffs/d921cc20ca6d96284266d13077929705) for the [LibGDX Extending the Simple Game](https://github.com/libgdx/libgdx/wiki/Extending-the-simple-game) tutorial.

In this part we will improve the **Game** and **Screen** classes by using the **KTX** counterparts. In addition we will improve the code a little bit with some Kotlin beest practices.

***

To use the [KTX app](https://github.com/libktx/ktx/blob/master/app/README.md) extension we first need to update our project's **build.gradle** file by adding a **ktxVersion** variable and a new dependency to our **core** project.
```Diff
allprojects {
    apply plugin: "idea"

    version = '1.0'
    ext {
        appName = "A simple libktx game"
        gdxVersion = '1.9.9'
        roboVMVersion = '2.3.6'
        box2DLightsVersion = '1.4'
        ashleyVersion = '1.7.3'
        aiVersion = '1.8.1'
+        ktxVersion = '1.9.9-b1'
    }

    repositories {
        //...
    }
}
// ...
project(":core") {
    apply plugin: "kotlin"

    dependencies {
        api "com.badlogicgames.gdx:gdx:$gdxVersion"
        api "org.jetbrains.kotlin:kotlin-stdlib:$kotlinVersion"
+        api "io.github.libktx:ktx-app:$ktxVersion"
    }
}
```
Re-sync your gradle project to be able to use the new **KTX app** extensions.

***

As mentioned in the [LibGDX Extending the Simple Game](https://github.com/libgdx/libgdx/wiki/Extending-the-simple-game) wikipedia page it is a good practice to use the **Game** and **Screen** class.
I think everyone who used these classes before knows that you will need to write your own _ScreenCache_ or something similar to avoid creating new screens all the time and to remember the old status of your screen when switching through them. <br>
The second things is that you always had to manually take care of **disposing** screens and usually you anyway want to do that when your Game's `dispose()` method is called.

Luckily for us LibKTX already takes care of that with its [KtxGame](https://github.com/libktx/ktx/blob/master/app/src/main/kotlin/ktx/app/game.kt) implementation. It will have an internal _ScreenCache_ and it will automatically dispose all screens when dispose is called.

Therefore our main game class will extend **KtxGame<KtxScreen>**. KtxGame has two optional parameters:
```Kotlin
class Game : KtxGame<KtxScreen>()
```
1. **firstScreen**: This will define the initial screen when starting up your game. Since our first screen will require some additional information we cannot pass it immediatly and therefore we don't specify it.<br>
In this case it will use the **emptyScreen()** implementation from LibKTX which is a **KtxScreen** implementation which overrides all **Screen** methods with an empty body
2. **clearScreen**: default is **true** which means that at the beginning of the **render** method KtxGame will automatically clear the screen before calling the screen's render method. In my opinion this is a desired behavior for almost every game and it is nice that LibKTX takes care of that for us automatically.<br>

    ```Kotlin
    inline fun clearScreen(red: Float, green: Float, blue: Float, alpha: Float = 1f) {
        Gdx.gl.glClearColor(red, green, blue, alpha)
        Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT)
    }
    ```

***

Besides **KtxGame** there is also **KtxScreen** and our screens (MainMenuScreen and GameScreen) will implement KtxScreen instead of the normal LibGDX Screen interface. <br>
This is also a convenient way to only implement those methods that you need since there is no _ScreenAdapter_ in LibGDX available.

You can add screens to your game via **addScreen** and change to a specific screen via **setScreen**.<br>
Note that you cannot add the same screen multiple times to the game. If you want to do that you first need to call **removeScreen** before adding the screen again.
```Kotlin
override fun create() {
    // ...
    addScreen(MainMenuScreen(this))
    setScreen<MainMenuScreen>()
    super.create()
}
```

***

TODO other code improvements and code snippet for the changes. Also link to new repository branch containing the final code

***

This ends the basic LibKTX application section. We did not cover all the code which is in this class as this will be done in their specific sections.<br>
For example we did not talk about the **inject()** part of the LoadingScreen parameters. That will be mentioned later on in the [inject](https://github.com/Quillraven/SimpleKtxGame/wiki/Inject) section.