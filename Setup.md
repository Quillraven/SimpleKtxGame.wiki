Seems like you are interested to learn something new today! Good to hear ;)

Like with any other game we need to start with setting up our development environment.

I will use [IntelliJ](https://www.jetbrains.com/idea/) as IDE which should be similar to [Android Studio](https://developer.android.com/studio). 
I won't explain how it works in Eclipse since I would not recommend this IDE unless you are working on a Rich Client Platform project which we don't.
The version that I use while writing this page is 2019.2 with LibGDX 1.9.10 and LibKTX 1.9.10-b1.

To start it off download the latest version of [LibGDX Setup Jar](https://libgdx.badlogicgames.com/nightlies/dist/gdx-setup.jar) and run it.
Provide the mandatory information according to your needs **but before** you click on **Generate** you should click on **Advanced** and tick **Use Kotlin** (refer to screenshot below).

In my case it mentions that I have a newer version for a couple of things. Just accept the newer versions and continue with generating your project files.

After that open the generated **build.gradle** file as mentioned in the setup window at the end.

![Setup](https://www.dropbox.com/s/8cliuapt4c2k3b1/setup.PNG?raw=1)

***

Most likely your IDE will mention some warnings about deprecations and other stuff. Just ignore them. The reason is that LibGDX tries to support all important IDEs including eclipse and it also tries to stay compatible with older devices/versions of android/IOS and therefore those warnings are to be expected.

***

Convert your **DesktopLauncher** and **Game** class to Kotlin, add `lateinit` to the batch and img variable in your **Game** class and setup a run configuration. If everything works you should see the usual empty libgdx game window with the bad logic texture and a red background.

```kotlin
class Game : ApplicationAdapter() {
    lateinit internal var batch: SpriteBatch
    lateinit internal var img: Texture
```

![Convert](https://www.dropbox.com/s/uk7gzb06y5ep91q/convert.png?raw=1)
![Create run configuration](https://www.dropbox.com/s/1dxp886km2tka1p/run.png?raw=1)
![Update configuration](https://www.dropbox.com/s/5ucdepqz1xaryng/run-config.png?raw=1)
![Empty game screen](https://www.dropbox.com/s/rlhe6h20m7da8co/empty-game.png?raw=1)
