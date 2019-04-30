Seems like you are interested to learn something new today! Good to hear ;)

Like with any other game we need to start with setting up our development environment and unfortunately there are a few small pitfalls as of today (2019-04-30).
However, there are of course solutions! And it is actually a very minor effort to start with a **clean and up to date empty project**.

I will use [IntelliJ](https://www.jetbrains.com/idea/) as IDE which should be similar to [Android Studio](https://developer.android.com/studio). 
I won't explain how it works in Eclipse since I would not recommend this IDE unless you are working on a Rich Client Platform project which we don't.

To start it off download the latest version of [LibGDX Setup Jar](https://libgdx.badlogicgames.com/nightlies/dist/gdx-setup.jar) and run it.
Provide the mandatory information according to your needs **but before** you click on **Generate** you should click on **Advanced** and tick **Use Kotlin** (refer to screenshot below).

After that open the generated **build.gradle** file as mentioned in the setup window at the end.

![Setup](https://www.dropbox.com/s/8cliuapt4c2k3b1/setup.PNG?raw=1)

***

You will notice that your IDE will mention some warnings about deprecations and other stuff and I personally always hate those things. Luckily for you I wasted hours of my time to find solutions for it and you can simply follow those instructions now or just take the gradle files from the repository as reference ;)

**To get rid of the warnings, get compatible with Gradle 5.x and to start the DesktopLauncher as normal Kotlin run/debug do the following**:
1. Replace all **compile** with **api** in your gradle files. In some cases **implementation** would be fine as well but api did the trick for me. E.g.:

    ```Diff
    dependencies {
    -    compile project(":core")
    +    api project(":core")
    -    compile "com.badlogicgames.gdx:gdx-backend-lwjgl:$gdxVersion"
    +    api "com.badlogicgames.gdx:gdx-backend-lwjgl:$gdxVersion"
    -    compile "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-desktop"
    +    api "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-desktop"
    -    compile "org.jetbrains.kotlin:kotlin-stdlib:$kotlinVersion"
    +    api "org.jetbrains.kotlin:kotlin-stdlib:$kotlinVersion"
    }
    ```

***

2. Remove the eclipse specific stuff. After the first two steps you should have no more warnings.
Remove following from your **desktop build.gradle**

    ```Gradle
    eclipse {
        project {
            name = appName + "-desktop"
            linkedResource name: 'assets', type: '2', location: 'PARENT-1-PROJECT_LOC/android/assets'
        }
    }
    ```

    Remove following from your **core build.gradle**

    ```Gradle
    eclipse.project {
        name = appName + "-core"
    }
    ```

    Remove following from your **android build.gradle**

    ```Gradle
    // sets up the Android Eclipse project, using the old Ant based build.
    eclipse {
        // need to specify Java source sets explicitly, SpringSource Gradle Eclipse plugin
        // ignores any nodes added in classpath.file.withXml
        sourceSets {
            main {
                java.srcDirs "src", 'gen'
            }
        }

        jdt {
            sourceCompatibility = 1.6
            targetCompatibility = 1.6
        }

        classpath {
            plusConfigurations += [ project.configurations.compile ]        
            containers 'com.android.ide.eclipse.adt.ANDROID_FRAMEWORK', 'com.android.ide.eclipse.adt.LIBRARIES'       
        }

        project {
            name = appName + "-android"
            natures 'com.android.ide.eclipse.adt.AndroidNature'
            buildCommands.clear();
            buildCommand "com.android.ide.eclipse.adt.ResourceManagerBuilder"
            buildCommand "com.android.ide.eclipse.adt.PreCompilerBuilder"
            buildCommand "org.eclipse.jdt.core.javabuilder"
            buildCommand "com.android.ide.eclipse.adt.ApkBuilder"
        }
    }
    ```

    Remove following from your **project build.gradle**

    ```Gradle
    apply plugin: "eclipse"
    // ...
    tasks.eclipse.doLast {
        delete ".project"
    }
    ```

***

3. For **Gradle 5.x compatability** change the following in your **desktop build.gradle** file

    ```Diff
    task dist(type: Jar) {
    -       from files(sourceSets.main.output.classesDir)
    +       from files(sourceSets.main.output.classesDirs)
        from files(sourceSets.main.output.resourcesDir)
    -       from {configurations.compile.collect {zipTree(it)}}
    +       from {configurations.compile.collect {it.isDirectory() ? it : zipTree(it)}}
        from files(project.assetsDir);
 
        manifest {
            attributes 'Main-Class': project.mainClassName
        }
    }
    ```

***

4. To run your DesktopLauncher as normal Kotlin run/debug configuration, you will need to add the following lines to your **build.gradle desktop** file. Otherwise it cannot load the DesktopLauncher main class.

    ```Gradle
    dependencies {
        runtimeClasspath files("../core/build/classes/kotlin/main")
        runtimeClasspath files("build/classes/kotlin/main")
    }
    ```

***

5. Now you should be ready to go! You can change your **gradle-wrapper.properties** file to use Gradle 5.x

    ```Gradle
    distributionUrl=https\://services.gradle.org/distributions/gradle-5.1.1-all.zip
    ```

    and also use the latest gradle build version in your **project build.gradle** file

    ```Gradle
    classpath 'com.android.tools.build:gradle:3.4.0'
    ```

***

6. Convert your **DesktopLauncher** and **Game** class to Kotlin and setup a run configuration. If everything works you should see the usual empty libgdx game window with the bad logic texture and a red background.
    ![Convert](https://www.dropbox.com/s/uk7gzb06y5ep91q/convert.png?raw=1)
    ![Create run configuration](https://www.dropbox.com/s/1dxp886km2tka1p/run.png?raw=1)
    ![Update configuration](https://www.dropbox.com/s/5ucdepqz1xaryng/run-config.png?raw=1)
    ![Empty game screen](https://www.dropbox.com/s/rlhe6h20m7da8co/empty-game.png?raw=1)
