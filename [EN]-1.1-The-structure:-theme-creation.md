# Theme creation: the structure
A theme is actually a folder that will then be compressed with special software (call sielo-compile and soon directly integrated Sielo). So, for example, we will call "root of the theme" the root of the file. However, for the theme to work properly, this folder must respect certain rules.

## The files
Name of the file | Importance | Role of the file | File location
-------------- | ---------- | --------------- | ----------------------
main.sss | **mandatory** | Contains the SSS code of the theme. | *theme root*
windows.sss | **optional** | Contains the SSS code of the Windows-specific theme. | *theme root*
linux.sss | **optional** | Contains the SSS code of the Linux-specific theme. | *theme root*
mac.sss | **optional** | Contains the SSS code of the macOS-specific theme. | *theme root*
theme.info | **mandatory** | Contains all theme information, such as name, author, etc. | *theme root*
theme.png | **mandatory** | Theme icon. | *theme root*
index.theme | **optional** | Indicates the location of the theme icons. | *Root of the theme or root of the folders `light` and `dark`*
`icon`.png | **optional** | a theme icon where `icon` is the name of the icon. | *Anywhere except at the root of the theme*