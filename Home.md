# Welcome
Welcome to the TypoLibrary wiki!

This wiki page will show you how you can use the TypoLibrary in dev environment.

## Installation Guide
Before you can install the library and use it as your project's dependency. You need to have a GitHub token.

### The `gradle.properties` file

In order to keep your GitHub token secret and safe. You need to put it somewhere inside your pc, not in the project directory. Therefore, the "external" `gradle.properties` file is required.
 
#### Set the `GRADLE_USER_HOME` Environment Variable

This is not a compulsory step, but it is recommended to do.

1. Open `Advanced System Settings` -> `Environment Variables...`

2. At the `System Variables` group at the bottom. Press the `New...` button (the one at the bottom, not at the middle).

3. Type `GRADLE_USER_HOME` for the variable name and the absolute directory path that you want to put the `gradle.properties` file.

4. OK continuously until you exit the `Advanced System Settings` screen.

#### The Last Steps
5. Go to the directory that you just used to set the `GRADLE_USER_HOME` property and create the `gradle.properties` file.

6. Fill the file with 2 following lines:

```gradle
username = YourGitHubUserName
token = TheTokenGoesHere
```

### Create the token.
1. Open on [this link](https://github.com/settings/tokens/new) on another tab to enter your user token page.

1.1 Advisory: For safety reasons, you should not set your expiration period to `No Expiration`. `30 Days` (Default) is recommended.

2. Click on the `read:packages` checkbox.

3. Scroll to the end of the page and click on `Generate Token`. After that you will be redirected to the token list page but **DO NOT CLOSE OR REFRESH THE TAB**

4. Copy the generated token and **make sure to save it in the [`gradle.properties` file](#the-gradleproperties-file).** because you won't be able to see it again.


### Import the library as dependency.

Now go to your project and open the `build.gradle` file.

Add this line to the `repositories` block:
```gradle
repositories {
    // Add these following lines.
    maven {
        url = uri("https://maven.pkg.github.com/KhanhPham05/TypoLibrary")
        credentials {
            username = property('username')
            password = property('token')
        }
    }
}
```

After that you add this to the `dependencies` block (**make sure to put it below the `minecraft` dependency**):
```gradle
dependencies {
    minecraft ....
    
    //Add these following lines.
    implementation fg.deobf("com.khanhtypo:typolibrary:${typo_lib_version}") {
        transitive false
    }

}
```

After that you add the `typo_lib_version` property to your `gradle.properties` file. The value should be the latest version of the library.

Finally, reload the Gradle project.

### (Optional) View version list
TL;DR : [click here](https://github.com/KhanhPham05/TypoLibrary/packages)

In order to see what the latest version is, you can visit the link: https://github.com/KhanhPham05/TypoLibrary/packages


### (Optional) Get the source jar
Go to the link in [the previous section](#optional-view-version-list) then find the `typolibrary-VERSION-source.jar` and save the source jar.
Then go to the IDE and locate the directory where the imported library jar is located. Finally, move the newly downloaded source jar to that directory (it should stand next to the `typolib-VERSION_mapped_MAPPING.jar`)