## Getting Started
1. Download [Anaconda](https://www.continuum.io/downloads#_windows) for Python 2.7
2. Download [Atom](https://atom.io/) (Text editor we will be using)
3. Download [Cygwin](https://cygwin.com/install.html) (More universally accepted commands in the command prompt)

Ensure that you can run `python` from the command line. (Start Menu + Search CMD)
```bash
C:\Users\CLee\Documents\learning>python
Python 2.7.11 (v2.7.11:6d1b6a68f775, Dec  5 2015, 20:40:30) [MSC v.1500 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

Ensure that you can run `ls` from the command line (Remember to exit out of python interpreter by doing `exit()`)
```bash
C:\Users\CLee\Documents\learning>ls
LICENSE  README.md  cluster  requirements.txt  scripts  setup.py  static  templates  tests
```

If you can't run `ls`, you need to edit your System Environment Variables.<br>
1. Go to Start Menu<br>
2. Search `edit the system environment variables`<br>
3. Click on `Environment Variables`<br>
3. Find PATH in the second box and select Edit<br>
4. Click New and put in `C:\cygwin64\bin` or `C:\cygwin\bin` (whichever one you have)<br>
5. Ok out of everything and restart your command prompt.

### Using the command prompt
We will be using the command prompt to navigate directories (folders), open `Atom`, and run `python`.
When you first open up the command prompt, it will start you in your user's `Home` directory. That's usually something like `C:\Users\<username>\`.

Learn these simple commands (always lowercase):

1. `ls` - lists the contents of the current working directory

2. `cd` - change directory to a path relative to your current working directory or an absolute path
    ```bash
    #This is a relative path. .. means go up one. 
    $ cd ..
    #This means go up 2 folders
    $ cd ../..
    #This means cd into `somefolder` that is in the current directory
    $ cd somefolder 
    #This is an absolute path
    $ cd C:\Python27\
    # Worth noting that while in windows you use \ not / for paths.
    ```

3. `mkdir` - make a new folder
    ```bash
    # This makes a new folder called newfolder
    $ mkdir newfolder
    ```

4. `rm` - this deletes files
    ```bash
    # Deletes a file called somefile
    $ rm somefile
    ```
    
### Using Atom
To write our Python scripts, we will be using Atom. Atom has a lot of nice plugins you can find online, if you're interested.
For now, I'll assume you have the basic installation (whatever that means).

```bash
$ atom [folder or filename]
```

You usually want to open Atom in a folder so that you can see the folder manager with all your files in a left-side panel in Atom. You can create, navigate, delete, and duplicate files and folders from that panel.

### Running scripts
```bash
$ python scriptname.py
```

Remember, all paths must be relative to your current directory or an absolute path.