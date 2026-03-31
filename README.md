# manifest-per-file-per-application
I have walked through all the sub-directories of various Windows applications,  
I have tried extracting the embedded manifest (resource 24) of most binary files,  
sys, dll, exe, sfx, ...  
beautified the xml, and merge it with a proprely formatted one,  
there are couple of manifest-related tweaks that might come in useful,  
DPI, long file name, and segmented heap,  
along with OS compatibility.  
I have applied this registry patch to favor external (side-by-side) manifest files  
over the one that is (potentially) embedded in the binary file,  
this means that for a file named `foo.exe` there is a `foo.exe.manifest` in the same folder,  
it also means that there is no need to change the binary file itself, which will invalidate its certificate.  
this repository includes just a ton of `.manifest` files,  
in the same folder tree you'll find for few applications.  

I will add one or two from time to time,  
but for now,  
I was especially interested in programs that try to load a lot into the RAM (or page RAM),  
for example virtual machines (vmware workstation, oracle virtualbox),  
as well as programs such as 7zip.

In Windows 10, I even had one for various system file in the windows dir,  
to try to support long-file-names.  

now, in Windows 11 26H1, there is a built-in switch that tries to handle the global support,  
so all left was to "patch" each program that might be able to need it...

<hr/>

here are two registry "patches" that are useful.  

one is the favoring of external manifest over embedded ones (requires reboot, probably)  

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\SideBySide]
"PreferExternalManifest"=dword:00000001

;note. this is probably not needed, or wrong.
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion]
"PreferExternalManifest"=dword:00000001
```

and another one just to make sure the long file name support is activated, otherwise the manifest entry won't do a thing.. 

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem]
"LongPathsEnabled"=dword:00000001
```


note that having those values in the program manifest (either embedded or side-by-side, i.e. external)  
probably won't do much, but.. it might!  





