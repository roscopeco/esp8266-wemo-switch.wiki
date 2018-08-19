This is a (hopefully) quick-start guide to getting the project built. We're using Sloeber here, although depending on your level of experience with this stuff you may find it easier to use the Arduino IDE (https://www.arduino.cc/en/Main/Software). 

Certainly if this is your first time building a hardware project, we recommend you start with the Arduino IDE as this
can help eliminate a lot of problems you may face with getting your board recognised by your computer and flashing the firmware.

All that said, the following _should_ get you started with Sloeber. These instructions work for us, on Linux. YMMV.

## Quick-start with Sloeber

- These instructions probably won't work for Windows. 

  - If you're on Windows, you'll probably need drivers for your USB-to-serial (or board if using
    a development board). For the NodeMCU, the following seem to work (but may not be the 
    appropriate/safe drivers): 
    https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

  - There are know issues with Sloeber on Windows 10. You may find it easier to use the 
    Arduino IDE.

  - We don't develop on Windows, so are unable to provide platform-specific assistance.

- Install Sloeber from http://www.baeyens.it/eclipse/ (Drop-down the `Install` menu and
  choose your OS from the `Stable` section).

- Extract the archive tarball somewhere sane.

- Connect your board (On Linux just connecting it via USB should do the trick. You may need
  to watch dmesg to see the device path when it's connected. YMMV on other platforms).

- Start sloeber-ide from the extracted directory. Wait a while for it to finish downloading 
  and installing.

- Open menu `Arduino -> Preferences`, then select `Platforms and Boards` in the left pane. 

- Open up `esp8266` in the tree, then `esp8266` and check the latest version (tested against 2.4.2).

- Click `Apply & close`.

- Wait a while for the board libraries to be downloaded.

- Go to `File -> Import` and then select `Git -> Projects from Git`.

- Paste `git@github.com:roscopeco/esp8266-wemo-switch.git` into the URI field. This should 
  auto-populate the rest of the fields. Hit `Next` (**not** Finish!).

- Ensure `master` branch is checked. Hit `Next`.

- In `Destination`, enter a suitable directory for the code (or accept the default).

- Click `Next`.

- Ensure `Import using the New Project wizard` is selected, and hit `Finish`.

- In the next window, select `Create Arduino Sketch`, and hit `Next`.

- Enter a suitable project name. You can choose anything you like here.

- Drop down the `Platform folder` and select the `esp8266` option (the path ending `esp8266/2.4.2`,
  or whatever version you installed earlier).

- In the `Board` drop-down, select a suitable board to match your hardware. In our case, this
  is `NodeMCU 1.0 (ESP-12E Module)`. YMMV - if you're using a different board, you may need to 
  google around and/or experiment to find a suitable board setting.

- Set up the CPU Frequency, debug and erase to suit your board/setup.

- Hit `Finish`. You should now have a new project with the name you selected earlier, ready to 
  build and upload. You can verify this by going to the `Arduino` menu, and selecting
  `Verify`.

- Upload to the board with `Upload sketch`.

If you have problems connecting to your board, there are a number of issues to check. We **strongly**
recommend you try the Arduino IDE and ensure this can connect to your board, and then from there
try to debug why Sloeber cannot connect.