# Review in progress

## Content
1. [General](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Getting-Started#1-general)
2. [Unity & Visual Studio](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Getting-Started#2-unity--visual-studio)
3. [KanBoard Account](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Getting-Started#3-kanboard-account)
4. [Git Configuration](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Getting-Started#4-git-and-unity-configuration)

## 1. General

This page contains all of the informations you need to take your first steps in the project.
Remember that if you want to be very efficient in the project, you should read all the pages present in the _**General**_ section of the Wiki.
Don't forget that this may be hard and you can, sometimes, have a lack of motivation. But we have a solution to this issue.

In case of demotivation, Break Glass<br>
% //////////////// %<br>
% //////////////// %<br>
% [Motivation Kit](https://www.youtube.com/watch?v=5-sfG8BV8wU) %<br>
% //////////////// %<br>
% //////////////// %<br>

Well, let's start your tour in our wonderfull Velandel World ! :clap:

## 2. Unity & Visual Studio

First at all, you have to download and install Unity and Visual Studio.

**_Versions at the date of this post :_**<br>
**_Unity : Unity 2017.2.0f3_**<br>
**_Visual Studio : 2017_**<br>

* Step 1 : Download the latest version of Unity by following this [link](https://store.unity.com/fr/download?ref=personal). Check the box and click on Download. Once the executable is downloaded, just launch it and follow the instructions on the screen. At a certain point, the installer will ask you what component you want to install, please ensure that you checked the correct box as shown as the following picture.
![InstallerUnity](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/InstallerUnity.png)

**_Don't forget to check the Linux/Mac Support if you are not running on windows._** 
Also these elements are required for the projects but you can also check other components if you want.

* Step 2 : Unity is now instyalled. It is time to download and install Visual Studio. You can download the latest version of Visual Studio by clicking on the following [link](https://www.visualstudio.com/fr/thank-you-downloading-visual-studio/?sku=Community&rel=15). Once it is download, you just have to install the Visual Studio Community 2017 and follow the instructions on the screen.

* Step 3 : Now, you have to configure Unity to make it automatically works with Visual Studio. Open the Preferences by clicking on **_Edit > Preferences** 

![Preferences](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/PreferencesUnity.png)

* Step 4 : A new window appears. Select the **_External Tools_** section and click on the **_External Script Editor Menu_**. Now you just have to select the Visual Studio option in the list. Also, take a look at the **_Editor Attaching_** : The box must be checked on.

![UnityExternalTool](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/UnityExternalTool.png)


## 3. KanBoard Account
You are now ready to work on Unity and make your first codes and GameObjects. Congratulations ! 
Now, you need to create your KanBoard account. If you do not know what is KanBoard, do not worry. Everything will be explained later in the wiki. 
Open the following link in a new Tab: https://velandelstudio.com/ 
This is the link of our organization, and you will find everything you need to develop in great conditions.

![SignUp KB](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/SignUpKB.png)

You just have to click on the _**Sign Up**_ button to open a new window and fill the blank with correct informations as shown in the example below. Please, be sure to **_Enable email notifications_**!

![SignUp KB Form](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/SignUpKBForm.png)

Once it is done, KanBoard will send you a mail at the adress you provided. This process can take several minutes so, please take a coffee. 

![Mail Validation](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/ValidateAccount.png)

When you receive the mail (check your spamms !), you just have to click on the link to activate your account and then, you can connect on the Kanboard. 

Once connected, you will see that there is no project. Do not panic! You just have to wait an admin to confirm your account and add you to project. This seems to be a heavy process but it is necessary to ensure the security of the project.

Congratulations, you now have a KanBoard account ! Brace yourself, You are only at one step to go.

## 4. Git and Unity Configuration
As you should probably know, Git is an amazing versioning tool that works pretty well with codes. But, you should also know that, in Unity, we work with elements such as GameObjects, Prefabs, and many stuffs write in binaries. The problem is that it is litteraly impossible to compare version of binaries elements and commit these elements will generate tons of conflicts impossible te resolve. 

In order to fix this issue, we need to configure Unity and Git to make them work together. The main goal is to transform all binaries informations (prefabs, scenes, whatever) in something readable by git. In that way, Git will be able to compare versions of our GameObjects. And there is tool for that called YAML which is able to transform every GameObjects in a complete String format file.

* Step 1 : Open the Editor Settings by clicking on **_Edit > Project Settings > Editor_** 

![Open Editor Settings](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/EditorSettingsUnity.png)

* Step 2 : In the Editor Settings window, set the **_Version Control Mode = Hidden Meta Files_** and **_Asset Serialization Mode = Force Text_**

![Editor Settings Config](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/EditorSettingsOptionsUnity.png)

* Step 3 : **_Close Unity_**

* Step 4 : Last step to go ! You now need to configure Git to ask him to also check these file when merges occur. 
To do that, you have to find your .gitconfig file. Most of the time the file can be located at :<br>
`C:\Users\<Your_User_Name>\.gitconfig` <br>
Edit it with a text editor (notepad++ recommanded) and at, next to the elements already present :<br>
`[merge]`<br>
    `tool = unityyamlmerge`<br>
`[mergetool "unityyamlmerge"]`<br>
    `trustExitCode = false`<br>
    `cmd = "C:\\Program Files\\Unity\\Editor\\Data\\Tools\\UnityYAMLMerge.exe" merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"`<br>
**Please note that the "C:\\Program Files\\Unity\\Editor\\Data\\Tools\\UnityYAMLMerge.exe" can be different on your computer. Make sure to locate where Unity is installed and check the path to the UnityYAMLMerge.exe**
**Also, ensure tu put double antislash (\\) and not simple antislash or slash (\ or /) in the path.**

* Step 5 : Have fun on your fresh dev' environment !
