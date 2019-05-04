Seems like you are very interested to learn something if you got that far - very good! This section will be a little longer but it is also a very crucial part of **2D-game development**. <br>
We are going to introduce an [AssetManager](https://github.com/libgdx/libgdx/wiki/Managing-your-assets) which takes care of our assets like textures, music and sounds. Also, we will **pack** our textures and create a [TextureAtlas](https://github.com/libgdx/libgdx/wiki/Texture-packer) to avoid **binding textures** which is a relatively expensive process in OpenGL. To make our life easier we will use the [LibKTX assets](https://github.com/libktx/ktx/blob/master/assets/README.md) extensions. <br>
I will not explain the details of all these concepts in this tutorial as they are already covered in the linked wikis. Please, if you have no experience yet with asset management then check out the different links first. Otherwise you will be overwhelmed by this section.

***

First thing to do? Yeah ... I know you guessed it already ... well, here is our updated **project's build gradle**.

```Diff
    // ...
    api "com.badlogicgames.gdx:gdx:$gdxVersion"
    api "org.jetbrains.kotlin:kotlin-stdlib:$kotlinVersion"
    api "io.github.libktx:ktx-app:$ktxVersion"
+   api "io.github.libktx:ktx-assets:$ktxVersion"
    api "io.github.libktx:ktx-collections:$ktxVersion"
    api "io.github.libktx:ktx-graphics:$ktxVersion"
    api "io.github.libktx:ktx-log:$ktxVersion"
    // ...
```

Next we will create our **AssetManager** which takes care of loading, unloading and accessing our assets. Let's update our **Game** class accordingly. Note that we are also going to rename our **MainMenuScreen** to **LoadingScreen** as it fits the purpose of that screen better with the upcoming changes to it.

```Diff
class Game : KtxGame<KtxScreen>() {
    val batch by lazy { SpriteBatch() }
    // use LibGDX's default Arial font
    val font by lazy { BitmapFont() }
+   val assets = AssetManager()

    override fun create() {
-       addScreen(MainMenuScreen(this))
-       setScreen<MainMenuScreen>()
+       addScreen(LoadingScreen(this))
+       setScreen<LoadingScreen>()
        super.create()
    }

    override fun dispose() {
        batch.dispose()
        font.dispose()
+       assets.dispose()
        super.dispose()
    }
}
```

So, now that we have got our **AssetManager** we also want to do something with it so it does not get bored! Let's define our **assets** for the game. We will follow a similar approach as mentioned in the [LibKTX assets documentation](https://github.com/libktx/ktx/blob/master/assets/README.md) which means we are creating **enums** for our assets. We will do that for each _type_ of asset. <br>
We will also add our own **extension methods** to conveniently load and access our assets. We use the **LibKTX load** and **getAsset** extensions for that. Here is the code of our **EAssets** file:

```Kotlin
import com.badlogic.gdx.assets.AssetManager
import com.badlogic.gdx.audio.Music
import com.badlogic.gdx.audio.Sound
import com.badlogic.gdx.graphics.g2d.TextureAtlas
import ktx.assets.getAsset
import ktx.assets.load

// sounds
enum class SoundAssets(val path: String) {
    Drop("sounds/drop.wav")
}

inline fun AssetManager.load(asset: SoundAssets) = load<Sound>(asset.path)
inline operator fun AssetManager.get(asset: SoundAssets) = getAsset<Sound>(asset.path)

// music
enum class MusicAssets(val path: String) {
    Rain("music/rain.mp3")
}

inline fun AssetManager.load(asset: MusicAssets) = load<Music>(asset.path)
inline operator fun AssetManager.get(asset: MusicAssets) = getAsset<Music>(asset.path)

// texture atlas
enum class TextureAtlasAssets(val path: String) {
    Game("images/game.atlas")
}

inline fun AssetManager.load(asset: TextureAtlasAssets) = load<TextureAtlas>(asset.path)
inline operator fun AssetManager.get(asset: TextureAtlasAssets) = getAsset<TextureAtlas>(asset.path) 
```

Let's move on to our **MainMenuScreen** and rename it to **LoadingScreen**. This screen is now responsible to load our game assets. We override the `show` method to do that. It uses our `load` extension that we defined for each of our asset _types_.

```Kotlin
override fun show() {
    MusicAssets.values().forEach { game.assets.load(it) }
    SoundAssets.values().forEach { game.assets.load(it) }
    TextureAtlasAssets.values().forEach { game.assets.load(it) }
}
```

With these lines we told our assetmanager to queue our assets for loading! Now we need to tell the manager to really load it. For that we are using the `update` method which could later on be used to show a progressbar for the loading. Alternatively you can call `finishLoading` which blocks the game until all queued assets are loaded. As you can imagine this is not perfect once your assets get bigger and bigger as it might freeze your game for a couple of seconds.