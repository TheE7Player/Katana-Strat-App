# Katana

## Counter Strike Global Offensive Strategery Builder

> Do note: The application alone has a deadlock as the server and database does not exist. Please see the following application to download below.
> 
> https://archive.org/details/katana_202508

# Information

This repository aim is to allow you the user to access Katana outside of the deadlock put in place as the project is no longer active for many years.

After extracting and validating your checksums, ensure you have access to dnSpy. I will be using `version v6.1.7` with Admin privileges to allow us to recompile the `dll` file that will help us bypass the login screen.

It its recommended for `you`, the end user to generate this patch to avoid any threat actors abusing this approach to install trojans, malware, key logger etc. Use at your own discretion. **Never download or install from an untrusted source.**

# Patch 1: Deadlock Login Bypass

## Step 1: Find the DLL

After extracing, the `DLL` file we want to access is located in `\Katana_Data\Managed\Assembly-CSharp.dll`. Here is where the game logic relies in.

Create a backup of the dll, this will come in handy as a historic backup encase you somehow corrupt or removed important logic for the software.

Open this up via `dnSpy`, 32-bit version, with Admin Privileges - this is important, as you cannot rewrite the `DLL` or any changes without this.

Once loaded, Navigate from the Assembly Explorer tree on the left hand side of the window. Navigate to the following class: 

`Assembly-CSharp.dll` > `-` > `PMServer` (Might be shown as @ `02000030`).

 

## Step 2: Perform the patch

All unity classes contain a method called `Start`, this is the entry point that we are interested in for `PMServer`.

Right click the area of the `Start()` method, and select `Edit Method (C#)` 

( `CTRL`+`Shift`+`E` ). 



We want to replace the following:

```csharp
PMServer.CheckClientVersion();
```

With:

```csharp
PMServer.instance.sessionId = "csgo";
this.userId = 1;
this.profilePictureUrl = "";
this.NotifyPropertyChanged("profilePictureUrl");
this.userName = "<Select your name here>";
this.NotifyPropertyChanged("userName");
this.isBuilderUsable = true;
this.NotifyPropertyChanged("isBuilderUsable");
ServerDispatcher.instance.OnLoginSuccessful();
```

As long as `PMServer.instance.sessionId` is assign to any non-empty key character, your good to go. Select any userName you perfer to show in the main screen.



## Step 3: Saving the patch

Once you are happy, click on the compile button. Once you see the edits reflected onto the script code. Navigate to `File` > `Save Module`. You need to modify any settings, just ensure you are overwritting the `Assembly-CSharp.dll` (Assuming you made a backup of the original prior!).



And done! As long as you press the "Create new strategy" link, you can utilise the program finally!



> Do note, this patch (time of writing, 09/08/2025) does not allow you to save your work. This will still depend on the server requests. This might be available later in the patch, but this may not be implemented here. (Not a priority!)



Have fun playing with an old strategery application that no longer exists!


