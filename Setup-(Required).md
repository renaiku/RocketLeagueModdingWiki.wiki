# 1 - UDK
Download and install [this specific](https://www.dropbox.com/s/t1hw4wwnugyzmec/UDKInstall-2013-02-BETA.exe?dl=0) UDK version.<br/>
To be easier, you can install it in the root of your drive to be like:<br/>
`C:\UDK`

# 2 - Dummy Classes
Download [this classes](https://github.com/timunrue/RL-Dummy-Classes-v2)

Extract the zip file

Copy and paste **only** the folders in it (ProjectX and TAGame) there:

`C:\UDK\UDK-2013-02\Development\Src`

The two other files are just Github generated files, it's not needed.

# 3 - Make UDK aware of the Dummy Classes
Go in the following folder:

`C:\UDK\UDK-2013-02\UDKGame\Config`

and open the **DefaultEngine.ini** file with ([Notepad++](https://notepad-plus-plus.org/) or any other file editing software.

Under the heading [UnrealEd.EditorEngine] add the lines:

`+EditPackages=ProjectX
+EditPackages=TAGame`

It is sensitive to the order, so be sure they are in that order. It has to look like that:

`[UnrealEd.EditorEngine]
+EditPackages=UTGame
+EditPackages=UTGameContent
+EditPackages=ProjectX
+EditPackages=TAGame`

Save and close the file

NB: _The next time you open UDK, it will ask you to **recompile scripts**. Accept. A command line window will open. When it's finished, you will need to close the command line window manually and relaunch UDK again._

# 4 - Sticky Walls™
We need another step to make the editor Rocket League friendly.

Go to this folder:

`C:\UDK\UDK-2013-02\Development\Src\Engine\Classes`

Open the **StaticMeshActor.uc** file with Notepad++.


