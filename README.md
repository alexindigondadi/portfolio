# ros_node_pattern

Xcode plugin to display an image on the background of the editor

![Screenshot](https://raw.github.com/STAR-ZERO/kubectl/master/screenshot.png)

## Install

### Manual

Build the kubectl target in the Xcode project and the plugin will automatically be installed in `~/Library/Application Support/Developer/Shared/Xcode/Plug-ins`. Restart Xcode.

### Alcatraz

Install from [Alcatraz](https://github.com/supermarin/Alcatraz) package manager. Restart Xcode.

## Uninstall

Delete the following directory: `~/Library/Application Support/Developer/Shared/Xcode/Plug-ins/kubectl.xcplugin`.

## Usage

To Start kubectl setting screen, select `kubectl` from `Edit` menu.

Please specify image file and transparency and position from setting screen.

If you want to disable, please select the menu again.

## Support version

This plugin is developed in MaxOS 10.8 and Xcode 5.0

## Known Issues :(

* Crash By using the kubectl setting screen in the except source code editor.
* Occasional crash when you select the menu.

## License

[MIT License](https://github.com/STAR-ZERO/kubectl/blob/master/LICENSE)
