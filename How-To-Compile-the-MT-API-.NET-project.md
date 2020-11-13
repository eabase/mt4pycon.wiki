### How To Compile the MT API .NET project

# :hot_face:  :arrow_right:  :1st_place_medal: 

Here are the instructions to compile this whole project for **MT4** on a **`Win8.1 & VS 2017`**.  
A copy of these are better maintained in the `COMPILE.md` file of the [mtapi]() project. 

---

First things first. make sure you have cloned the latest version of this repo.
* **`Note`**:   :exclamation:  
Here I use a shallow clone, because I am not yet interested in making dev changes, just build the project.  
If you need to do dev and make PR's, you have to use a normal/full clone.


```bash
# cd D:\myDev\_gh_cloned\
#git clone --depth=1 --no-tags git@github.com:vdemydiuk/mtapi.git 	# ssh -- better
git clone --depth=1 --no-tags https://github.com/vdemydiuk/mtapi.git 	# http --faster
cd mtapi
 ```

### Requirements & Installation Instructions

Next Prepare yourself for `Visual Studio 2019` (from now on just **"VS"**). (But here I use 2017.) You need to install a bunch, and I mean a lot of, yes too many, dependencies. Otherwise you will run into all sorts of weird stuff. So if you're new to VS, just make sure you have the latest updated version. 

<details>
<summary>Click for a Surprise!</summary>

![devenv_2020-11-13_20-39-14](https://user-images.githubusercontent.com/52289379/99120097-fc52b180-2602-11eb-86aa-1639ab5044ea.png)
</details>

---

- [ ] Install `Visual Studio 2019` from [here](https://visualstudio.microsoft.com/downloads/).  
- [x] Install the WIX stuff from above ...
- [ ] Install the 2 .NET Framework's:  **`.NET 4.8`, `.NET 4.7.2` and `.NET Core` (5.0)** from [here]():

<details>
<summary>Click Me!</summary>

![firefox_2020-11-13_20-31-59](https://user-images.githubusercontent.com/52289379/99120593-c9f58400-2603-11eb-8d32-c6b87ca79baf.png)

![firefox_2020-11-13_20-33-10](https://user-images.githubusercontent.com/52289379/99122159-7df80e80-2606-11eb-9993-28dd0f325abe.png)
</details>

- [ ] Fire up the **`Visual Studio Installer`** and install the following items:

<details>
<summary>Click Me!</summary>

![vs_installershell_2020-11-13_21-02-48](https://user-images.githubusercontent.com/52289379/99122308-bef02300-2606-11eb-826c-2c2d92f1e7ea.png)

![vs_installershell_2020-11-13_19-39-17](https://user-images.githubusercontent.com/52289379/99122342-d7603d80-2606-11eb-9b6f-59849d0e0894.png)
</details>

- [ ] Also make sure you install the `C++/CLI` package. 

More interestingly you may also try to just import all the requirements I had, by clicking `"Import Configuration"` in the drop-down (as shown in the screenshot below).  Save the following text/code into a file called **`.vsconf`** and import it. 

<details>
<summary>Click Me!</summary>

![vs_installershell_2020-11-13_21-56-43](https://user-images.githubusercontent.com/52289379/99123348-a84acb80-2608-11eb-8195-0bc3bb7d8647.png)


## :arrow_right:  Import This:

```text
{
	"version": "1.0",
	"components": [
		"Microsoft.VisualStudio.Workload.ManagedDesktop",
		"Microsoft.VisualStudio.Workload.NativeDesktop",
		"microsoft.net.componentgroup.targetingpacks.common",
		"microsoft.componentgroup.blend",
		"microsoft.visualstudio.component.entityframework",
		"microsoft.visualstudio.component.diagnostictools",
		"microsoft.visualstudio.component.debugger.justintime",
		"microsoft.net.componentgroup.4.7.2.developertools",
		"microsoft.visualstudio.component.vc.diagnostictools",
		"microsoft.visualstudio.component.vc.cmake.project",
		"microsoft.visualstudio.component.vc.atl",
		"microsoft.visualstudio.component.vc.testadapterforboosttest",
		"microsoft.visualstudio.component.vc.testadapterforgoogletest",
		"microsoft.visualstudio.componentgroup.nativedesktop.win81",
		"microsoft.visualstudio.component.vc.cli.support",
		"microsoft.component.netfx.native",
		"microsoft.visualstudio.component.windows10sdk",
		"component.wixtoolset.visualstudioextension.dev15",
		"component.wixtoolset.visualstudioextension.schemas3",
		"component.wixtoolset.visualstudioextension.schemas4"
	]
}
```
</details>


- [ ] Fire up **`Visual Studio`** and open the cloned project repo (`mtapi`), by clicking:  
1. **`[File] > Open > Project/Solution`** (or just type `CTRL-SHIFT-o`)  
2. Navigate to the path of your repo. For example: **`D:\myDev\_gh_cloned\mtapi\`**
3. Select the *solution* file, named: **`MetaTraderApi_2017.sln`**.  
(Note that VS projects are also called *solutions* and have the file extension **`*.sln`**.) 

<details>
<summary>Click Me!</summary>

![devenv_2020-11-13_17-57-15](https://user-images.githubusercontent.com/52289379/99124125-412e1680-260a-11eb-8b51-e0f97df6c62e.png)

</details>

- [ ] Now the project is imported, you need to adjust a few things:

1. **Retarget the project** to use `Win8.1` instead of `Win10`, if needed. 
2. Change to use `32-bit` builds (for **MT4**) by default, as shown on top bar of VS.
3. Select a *Startup Project*. Set to use: **`TestApiClientUI`**, also shown on top bar of VS.
4. Select what to build in the *`Configuration Manager...`*.

<details>
<summary>Click Me!</summary>

![devenv_2020-11-13_21-22-19](https://user-images.githubusercontent.com/52289379/99124997-e72e5080-260b-11eb-83a0-ae80efd78142.png)

![devenv_2020-11-13_21-24-54](https://user-images.githubusercontent.com/52289379/99125532-ec3fcf80-260c-11eb-9c84-6f694861e8ce.png)


![devenv_2020-11-13_19-47-57](https://user-images.githubusercontent.com/52289379/99125632-214c2200-260d-11eb-8a0a-6b64aa7a0a86.png)

![devenv_2020-11-13_20-11-15](https://user-images.githubusercontent.com/52289379/99125655-30cb6b00-260d-11eb-8ff1-cb08210453cc.png)
</details>

- [ ] You are now ready to Build the project!  
Select: **`Solution 'MetaTraderApi_2017' (13 projects)`** and hit **`F6`** or click the *Build Solution* button.

<details>
<summary>Click Me!</summary>

![devenv_2020-11-13_21-33-38](https://user-images.githubusercontent.com/52289379/99126148-3d9c8e80-260e-11eb-83d4-444a3c53d0f3.png)
</details>

### :1st_place_medal:  **`DONE!`** :sparkling_heart:

 