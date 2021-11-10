### Welcome to the mednaffe FAQ (Incomplete/WIP)

<br/>

* **How to remove a folder?**

    _Edit->Manage Folders->Delete_

<br/>

* **How to setup screenshots in games list?**

    _Edit->Manage Folders->Setup_

    Here you can set the paths to screenshots directories.

    Images must be png files and they must have the same name as the game selected.

<br/>

* **How to show only _.cue/.zip/.xxx_ files in list?**

    You can set filters per folder to show only files with those extensions:

    _Edit -> Manage Folders -> Setup -> Space-separated filter_
    ***
    ![mednaffe_filter2](https://user-images.githubusercontent.com/3890995/141135360-35037d65-edad-4259-8577-4b85a72b7808.png)
    ***

<br/>

* **Sega Saturn doesn't work and/or is disabled**

    Most likely you are using 32-bit version of mednafen emulator.

    From [documentation](https://mednafen.github.io/documentation/ss.html):

       By default and for the official releases for Windows, Saturn emulation is only compiled in for builds for some 64-bit architectures.

<br/>

* **How to assign multiple physical inputs to the same emulated input?**

    Just right-click on the widget and choose _'Add another input (OR)'_ item:

    ***
    ![mednaffe_multiple_input_2](https://user-images.githubusercontent.com/3890995/138389820-e1440b99-d953-4ea7-aeb3-7ab471a36fc7.png)
    ***

<br/>

* **Some folders are inaccessible with Flatpak version**

    Applications that are run with Flatpak have [limited access to the host environment](https://docs.flatpak.org/en/latest/sandbox-permissions.html).

    By default, Mednaffe as Flatpak [only allows access to the user’s home directory](https://github.com/flathub/com.github.AmatCoder.mednaffe/blob/master/com.github.AmatCoder.mednaffe.json#L16).

    But users can override this with `--filesystem=FILESYSTEM` option. Examples:

      flatpak --filesystem=host run com.github.AmatCoder.mednaffe

    or if you only want access to _/run/media_:

      flatpak --filesystem=/run/media run com.github.AmatCoder.mednaffe

    or even better, read-only:

      flatpak --filesystem=/run/media:ro run com.github.AmatCoder.mednaffe