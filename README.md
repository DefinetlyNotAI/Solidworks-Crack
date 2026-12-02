# SolidWorks Installation Guide

> [!NOTE]
> **Want more software or newer SolidWorks versions?**  
> Open an **Issue → Suggestion**, fill out the form, and let me know!  

## Where to Download SolidWorks?  
You can download the required files from:
- **[SolidWorks 2026](https://getintopc.com/softwares/3d-designing/solidworks-2026-free-download/)** (Not tested for this guide)
- **[SolidWorks 2025](https://getintopc.com/softwares/3d-cad/solidworks-2025-free-download/)** (Tested for this guide)
- **[SolidWorks 2024](https://getintopc.com/softwares/3d-cad/solidworks-2024-free-download/)** (Not tested for this guide)
- **[SolidWorks 2023](https://getintopc.com/softwares/analysis/solidworks-2023-free-download/)** (Tested for this guide)
- **[SolidWorks 2022](https://getintopc.com/softwares/solidworks-2022-free-download-6999973/)** (Not tested for this guide)
- **[SolidWorks 2021](https://getintopc.com/softwares/3d-cad/solidworks-2021-free-download/)** (Tested for this guide)

> Credit to [@mathe-man](https://github.com/mathe-man) in issue [#54](https://github.com/DefinetlyNotAI/Solidworks-Crack/issues/54) for the link to the 2026 install

> [!IMPORTANT] 
> This guide is based on the 2021 version, so newer versions may have slight differences. If you face major issues, open an **Issue**!  

### Important Requirements  
- **Windows OS** (Mac/Linux not supported)  
- **Microsoft Excel (Activated & Accessible)** – Required for SolidWorks to function  

### Alternative Links  
If the 2021 link fails, try this [archived link](https://web.archive.org/web/20210727190509/https://getintopc.com/softwares/3d-cad/solidworks-2021-free-download/). No guarantee it will work.  

> [!TIP]
> **Direct Linking Issues?**  
> If you encounter `ERR_ADDRESS_INVALID`, manually search:  
> **[Google: SolidWorks Cracked GetIntoPC](https://www.google.com/search?q=solidworks+cracked+getintopc)**  
> - Click the **first** result (must be `https://getintopc.com`)  
> - Avoid phishing sites!  

> **Hosting Suggestion Needed**  
> I want to host the 16GB file myself to reduce malware risk, but I don’t have donations to fund it.  
> **Know a free hosting solution?** Open an **Issue → New Suggestion** and share your ideas!  

---

## Resources
- The actual guide is [here](https://github.com/DefinetlyNotAI/Solidworks-Crack/blob/main/GUIDE.md), I advise using the video guide though!
- An **AI-optimized** version of this guide is available in the [repository](https://github.com/DefinetlyNotAI/Solidworks-Crack/blob/main/GUIDE%20Updated.md).  
- A [**video tutorial**](#Video-Guide) is also available for easier setup.  

⭐ **If this helped, leave a Star!** Also, check out my other projects!  

## Video Guide  
We successfully ported the tutorial video! Watch it **[here](https://definetlynotai.github.io/Solidworks-Crack/SolidWorks_2021_Tutorial.mp4)** online.  
Do note, this is based on the 2021 version of solidworks, and has been tested on `2021` and `2024`

---

## Common Issues & Fixes  

### 1. **License Error (-8 544 0)**  
- This is a Windows bug related to **[KB3072630](https://support.microsoft.com/en-gb/topic/ms15-074-vulnerability-in-windows-installer-service-could-allow-elevation-of-privilege-july-14-2015-f8098b21-9ab7-a0a6-bddb-a287351f4665)**  
- **No proper fix exists** – Using the **2021 version** is recommended.  
- This issue is **not caused by me** but by the software host.

> Apparently a valid fix can be done with the following:
> 
> "The application required netapi32.dll. You can obtain it through the Composer, then copy the file into the Program Files -> SolidWorks Corp -> SolidWorks directory. After that, launch SOLIDWORKS while disconnected from the internet."
> > Credit to [@Ahmadjerj](https://github.com/Ahmadjerj) in issue [#4](https://github.com/DefinetlyNotAI/Solidworks-Crack/issues/4#issuecomment-4005480541)

### 2. Missing UI / Boxes
If you find missing UI especially the T&C this can be fixed by the Text Scale.

To do so, Go to `Settings` -> `Display` -> `Text Size Scaling` must be set to 100%

> Credit to [@Bing Bong Dot Com](https://github.com/bingbongdotcom) in issue [#33](https://github.com/DefinetlyNotAI/Solidworks-Crack/issues/33)

### 3. **FlexNet Server Failure (Invalid Hostname)**  
FlexNet crashes if your hostname contains non-English characters (e.g., `ö`). To fix it:  

1. Open **Command Prompt** as Administrator  
2. Run:  
   ```cmd
   wmic computersystem where name="%computername%" call rename name="NewHostname"
   ```  
3. Restart your system & FlexNet server.  

### 4. Missing DLL Errors
Sometimes a dll file can be missing, the fix for this issue is found if you search the dll name and download it from this website [dll-files](https://www.dll-files.com). Make sure to scan for malware!!

---

## Extra Resources

- To uninstall solidworks due to a faulty installation or any issue. Check this [guide](https://github.com/DefinetlyNotAI/Solidworks-Crack/blob/main/Uninstall.md)
- To know more about the Suggestions feature, check out [this](https://github.com/DefinetlyNotAI/Solidworks-Crack/blob/main/Suggestion_Guideline.md) informative text
