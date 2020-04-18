<details>
<summary>Table of Contents</summary>

* [Mac OS users](#mac-os-users)
    * [Install with HomeBrew](#install-with-homebrew)
    * [Manual Install](#manual-install)
* [Linux users](#linux-users)
* [Test Installation](#test-installation)
</details>

---

In order to use RSDL you have to install SDL2 library on your system.

## Mac OS users

### Install with HomeBrew

1. Install HomeBrew:  
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
 
2. Install SDL with HomeBrew:
```bash
brew install sdl2
brew install sdl2_image
brew install sdl2_mixer
brew install sdl2_ttf
```

3. Ensure that following libraries are included in [_rsdl.hpp_](../blob/master/src/rsdl.hpp):
```cpp
#include <SDL2/SDL.h>
#include <SDL2/SDL_image.h>
#include <SDL2/SDL_mixer.h>
#include <SDL2/SDL_ttf.h>
```

4. To compile `rsdl.cpp`, you have to compile it with `-l` option to include _SDL2_, _SDL2_image_, _SDL2_ttf_ and _SDL2_mixer_ libraries.Run the following command:
```bash
g++ [your cpp files] rsdl.cpp -l SDL2 -l SDL2_image -l SDL2_ttf -l SDL2_mixer
```

### Manual Install

1. Download the latest SDL2 development library dmg file from the [SDL website](http://www.libsdl.org/download-2.0.php#source)
(currently latest version is 2.0.6)

2. Download SDL2_image development library from this [page](https://www.libsdl.org/projects/SDL_image/)

3. Download SDL2_mixer development library from this [page](https://www.libsdl.org/projects/SDL_mixer/)

4. Download SDL2_ttf development library from this [page](https://www.libsdl.org/projects/SDL_ttf/)

5. Now open these dmg files and copy **_SDL2.framework_**,**_SDL2_ttf.framework_** and **_SDL2_image.framework_** files to _/Library/Frameworks_

6. Replace SDL libraries inclusion in [_rsdl.hpp_](../blob/master/src/rsdl.hpp) with following ones:
```cpp
#include <SDL2/SDL.h>
#include <SDL2_image/SDL_image.h>
#include <SDL_mixer/SDL_mixer.h>
#include <SDL2_ttf/SDL_ttf.h>
```

7. To compile `rsdl.cpp`, you have to compile it with `-framework` option to include _SDL2_, _SDL2_image_, _SDL2_ttf_ and _SDL2_mixer_ libraries. Run the following command:

```bash
g++ [your cpp files] rsdl.cpp -framework SDL2 -framework SDL2_image -framework SDL2_ttf -framework SDL2_mixer
```

## Linux users

1. Make sure you have the following _apt-get_ repo:‍ `http://us.archive.ubuntu.com/ubuntu` (or any other mirror of that) and your _apt-get_ packages list is up to date.
**Generally you DO NOT need to do this step.**

    1. Open your repos list with the following command:
    ```bash
    sudo nano /etc/apt/sources.list
    ```

    2. Ensure that following line exists in the file, if it does not exists, add it to the file:
    ```bash
    deb http://us.archive.ubuntu.com/ubuntu trusty main universe
    ```
    
    Note that any other mirror (e.g. _ir.archive.ubuntu.com_) is sufficient.
    Also, `trusty` is the code name of your ubuntu version. Use appropriate codename instead.

    3. Update your _apt-get_ packages list:
    ```bash
    sudo apt-get update
    ```

2. Run command below to install SDL2, SDL2_image and SDL2_ttf packages  
```bash
sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev 
```

3. Ensure that following libraries are included in [_rsdl.hpp_](../blob/master/src/rsdl.hpp):
```cpp
#include <SDL2/SDL.h>
#include <SDL2/SDL_image.h>
#include <SDL2/SDL_mixer.h>
#include <SDL2/SDL_ttf.h>
```

4. To compile `rsdl.cpp`, you have to compile it with `-l` option to include _SDL2_, _SDL2_image_, _SDL2_ttf_ and _SDL2_mixer_ libraries.Run the following command:
```bash
g++ [your cpp files] rsdl.cpp -l SDL2 -l SDL2_image -l SDL2_ttf -l SDL2_mixer
```

# Test Installation

To test your installation download or clone the repository (from this [link](../)) and go into the downloaded directory, then run the `make` command to build the test file.  
Finally running `./test.out` should come up with a window with UT background. `./examle.out` is another example.

```bash
cd RSDL   
make    
./test.out
./example.out
```
