#Windows
## Environment variables
First you need .net framework 4.6.1
Second thing which you should do is adding a path to directory where Quicksilver.exe file is located.
You can do it by:
* go to Control Panel\All Control Panel Items\System
* click Change settings
* Advanced tab and next click Environment variables button
* Add full path into PATH variable

After that you will able to start quicksilver by typing _quicksilver_ into windows command prompt.

#Linux
## Environment variables
First you need mono 4.4 or higher. Because .net framework 4.6.1 is needed.
Second thing which you should do is adding a path to directory where Quicksilver.exe file is located.
You can do it by:
`export quicksilver='mono <full_path>/Quicksilver.exe'`
After that you will able to start quicksilver by typing _$quicksilver_ into terminal

## Arguments
When you run quicksilver without arguments it stats looking a _quicksilver.json_ file in local directory.
If _quicksilver.json_ is not present we will see an error information. When it starts you can stop it by pressing **ctrl+c** keys or typing **exit**.

* **help** show information about other arguments and how invoke quicksilver application
* **init** creates quicksilver.json file (similar to npm init)
* **dir_path** path where quicksilver.json file is located

