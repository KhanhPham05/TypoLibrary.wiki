# Welcome
Welcome to the TypoLibrary wiki!

This wiki page will show you how you can use the TypoLibrary in dev environment.

## Installation Guide
Before you can install the library and use it as your project's dependency. You need to have a github token.

### The `gradle.properties` file

In order to keep your github token secret and safe. You need to put it somewhere inside your pc, not in the project directory. Therefore, the "external" `gradle.properties` file is required.
 
#### Set the `GRADLE_USER_HOME` Enviornment Variable

This is not a compulsory step, but it is recommended to do.

1. Open `Advanced System Settings` -> `Environment Variables...`

2. At the `System Variables` group at the bottom. Press the `New...` button (the one at the bottom, not at the middle).

3. Type `GRADLE_USER_HOME` for the variable name and the absolute directory path that you want to put the `gradle.properties` file.

4. OK continuously until you exit the `Advanced System Settings` screen.

#### The Last Steps
5. Go to the directory that you just used to set the `GRADLE_USER_HOME` property and create the `gradle.properties` file.

6. Fill the file with 2 following lines :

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

