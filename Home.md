# instructions
## WARP (developed by Nick Dunstone)
Warp is a binary executable that uses simple cypher functions to encrypt and reformat any file, folders or folder tree in a matter of seconds: warp your source code into an encrypted txt file, keep it safe and untraceable! Warp runs on command line, in Linux and Windows OS. As an illustration of our development philosophy it only uses low level C++ functions.  
It is therefore extremely robust, dense, simple to deploy and backward compatible all the way down to Windows XP (we successfully run tests on a 2005 Windows XP laptop). Initial version was coded over 20 years ago, and though a few new features were added, WARP never needed any update to run on the more recent Windows or Linux versions. 

### Deployment
Deployment is extremely simple: Create a bin directory and set the windows path to point to it. You'll need this for all binaries in the EH suite in due course!
create a working dir and a random file (of copy any file in binary or text (create text if need be)).

### Commands
warp <filename> 
The above is the simplest it will encrypt with a default password (not much use). Default out is .war extension added
There's an option for the output to be text or a random name. You can also list files encrypted with a given password. You can encrypt different files with different passwords and list only ones with a given password
* -w (default)
* -R
* -r
* -Z prompts you for the password (encryption key) 
* -z <pwd> allows it on the command line.
You can also read the content without decrypting the file if it's text (-M -m options). 
* -M matches the file name against the one inside the file (regardless of what the actual name is) e.g. warp -M eric.txt
* -m will list the content (-m=more) even if the file is called abc.bin
* -L 
* -l 
* -s is subdirectory recursive search so you can do warp -L eric.* -s -Z which will look for files called eric.* hidden inside any file in the sub directory tree with password (prompted after -Z) -z to add pwd to command line
* -k
* -p
* -t



### Future evolutions
warp currently use  a propriatory 96 bits encryption algorithm. First improvement is to use instead AES-128 and SHA-3 for encryption. On top of this improvement of the current encryption standard, we want to add an additional layer of proprietary permutation, thus reinforcing the safety of the encrypted data (to be completed).  
Hash function: creates a hash of the file without decoding it, allowing builting it zero knowledge proof functionality