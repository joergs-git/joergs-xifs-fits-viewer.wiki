# The XIFS-FITS-VIEWER (quick'n dirty xifs,fits previews and selections and header infos)
![](https://github.com/joergs-git/joergs-xifs-fits-viewer/blob/main/screenshot.png)
This tool was born out of necessity.  I actually wanted to have a quick way to view headers in FITS files and to be able to adjust the classic main parameters (e.g. filters). Since I mainly work with XIFS files with Pixinsight, I realized that there are no tools at all that can display these images outside of PixInsight. Additionally I wanted a quick mouseless (keyboard based) way for tmy workflow of walking through the files of my nightly astro sessions. So I created a couple of keyboards shortcuts and no mouse-context-menus. There is also a little help window available with some hints.

In the course of the first implementations, a few little things came into play that support my workflow in the initial and pre-selection of captured astrophotographic image files. support. So in the end it was a bit more than just changing Fitz headers and displaying X IFS files.

The whole code is quick and dirty and does not necessarily correspond to high and development, but it works quite well so far. If you like, you are welcome to professionalize it.

The basic way of working is as follows:

* After starting the viewer, you open the directory in which the images are located. These are displayed with a slight stretching. The stretching parameters can be adjusted a little. 
* To make things quicker, I have defined some keyboard presets that can be called up quickly and easily using the number keys without having to work with the sliders.
* Once you have selected a file on the right list with the mouse, you can navigate up and down very easily using the arrow keys. If you want to (re)move a file but don't want to brutally delete it yet, you can use the backspace key to move it to a directory that I have called PreTrash. In this way you have a very quick way to perform an image review. If you also perform a backspace within the Pre Trash folder, the file is moved back into the main folder. (A real deletion does not take place within this tool for security reasons.)
* With full format sensors, 120 MB files can quickly accumulate and if you imagine that you have 1020 or 100 of them, loading and displaying these files naturally takes a certain amount of time and makes the process a little slow. That's why I've built in a small caching function, but also a preview mode. So if you press the **C key**, all the images in the directory are briefly loaded once, which of course takes a little while, during which you can get yourself a coffee. After that you can navigate at high speed using the arrow keys and make your selection.
* In the bottom left you see the fits headers from the currently selected file. As I usually don't care much about all of them and find it often hard to read and find what I'm usually really interested in, I simply colored those "white" to guide the eye by importance.

So far the most important things at this point.

* You can of course open the program using command line parameters. This is probably the quickest way. I have also created a monolithic self-executing file for myself with pyinstaller installer. This is a little more practical but delays the starting of the program considerably. But everyone as they like it.

Surely there are plenty of bugs in this. If someone wants to clean it up, you're welcome. What would be great if someone would like to create a port from python to c# or swift or whatever language to really create a high performance native version for MacOSX and Windows64x. Let me know if you do. 😃  

Greetings Joerg

**Known Issues:** 

a. Some xifs files seem to capsule fits headers a bit differently. In such cases a error message will appear and you have to select another by clicking with the mouse.

b. Changing fits header parameters (e.g. Filter from H to O) works but doesn't not always properly yet in all cases. However it's any easy way to simply change those parameters for multiple files in ont thep. So better don't trust it yet.


**Usage/Installation:**

1. Take the .py File (or copy&paste it) and place it on your computer 
2. On the command line enter something like `/python joergs-xifs-viewer_gemini_rev9a.py` to start the application 

or
if you prefer a stand-alone file and just double click instead of entering you have to create a self-executable first. 
e.g. by: `pyinstaller --onefile joergs-xifs-viewer_gemini_rev9a.py`

