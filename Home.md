## Git Installation ##

* Windows
  * Windows Installation
    * [Windows Git Download](https://git-scm.com/download/win)
    * Run install, click through defaults
  * Running git on Windows
    * You can use git either through Android Studio or with the Git Bash terminal.
      * [Instructions on how to use git through Android Studio](http://wii.logdown.com/posts/2013/11/15/android-studio-git-tutorial)
      * Git Bash terminal - [Here is a link to Git reference manuals and some good videos](https://git-scm.com/doc)
* Mac
  * Mac Installation
    * Install git by installing the xcode command line tools. You can initiate this install by opening Terminal and typing git. You will be prompted to install the xcode command line tools.
  * Running git on Mac OS
    * You can use git either through Android Studio or with the Mac terminal
      * [Instructions on how to use git through Android Studio](http://wii.logdown.com/posts/2013/11/15/android-studio-git-tutorial)
* Git one-time setup
  * Open a command line (terminal in Mac, Git Bash in Windows)
  * From the command line set your name and your email in the git config with the following command: 
    ``` 
    $ git config --global user.name "Your Name"
    $ git config --global user.email johndoe@example.com
    ```
  * From the same command line make a directory to house your code. I typically create folders under my home(Mac)/user(Windows) directory. My typical folder structure is: 
    ```  
      home/user directory
         dev
           git
             My Git Projects
    ```  
  * To make a directory from the command line use the *mkdir* command. To 
* Cloning FTC app code
  * Open a command line (terminal in Mac, Git Bash in Windows)
  * Change directory to your git directory. Example:
    ```
    cd ~/dev/git
    ```
  * Open your browser and navigate to [Our FTC app repository](https://github.com/IronCoreRobotics/ftc_app).
  * Click on the green "clone or download" button. Click the clipboard icon to the left of https://github.com/IronCoreRobotics/ftc_app.git.
  * Back in your command line type "git clone". Then right click and paste the repository address you copied from GitHub.
  * It should create an ftc_app directory. Type "ls" to confirm
