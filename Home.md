# Instructions for WARP (developed by Nick Dunstone)

Warp is a binary executable that uses cypher functions to encrypt and reformat any file, folders or folder tree in a matter of seconds: warp your sensitive data into an encrypted txt file, keep it safe and untraceable! Warp can be called programatically and runs on command line, in Linux and Windows OS. As an illustration of our development philosophy it only uses low level C++ functions: It is therefore extremely robust, dense, simple to deploy and backward compatible all the way down to Windows XP (we successfully run tests on a 2005 Windows XP laptop). 

## Deployment

Deployment is extremely simple: Create a bin directory and set the windows path to point to it. You'll need this for all binaries in the EH suite in due course!
create a working dir and you are ready to go.

## Commands

The default _warped_ output filename is the input file with the last dot changed to an underscore and the .war file extension appended. If no file name is supplied for a recovery / decyphering operation, the name of the original file is used. 

By default input files are deleted if the operation was successful. 

Files _warped_ with a given cypher key will only be recognised by the utility if the same key is supplied for decryption/listing. The order and position of switches with regard to other arguments is not relevant. 


`warp <filename> `


This is the simplest command. It will encrypt with a default password. Default output is .war extension added.
There's an option for the output to be text or a random name. You can also list files encrypted with a given password. You can encrypt different files with different passwords and list only ones with a given password
* -w (default)

`warp  -w testmsg.xml ` will encrypt the testmsg.xml file and create testmsg_xml.war encrypted file 
* -r -R
 
`warp  -r <filename> ` will allow you to decrypt a warped file using the **warped** file name (e.g. testmsg_xml.war)


`warp -R <filename> ` will allow you to decrypt a warped file using the **original** file name (e.g. testmsg.xml)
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



## Future evolutions

### Improved encryption level

This first version uses  a proprietary 96 bits encryption algorithm. First improvement is to use instead AES-128 and SHA-3 for encryption. On top of this improvement of the current encryption standard, we want to add an additional layer of encryption, based on a proprietary permutation algorithm, thus reinforcing the safety of the encrypted data (to be completed).  

### Hash function

Calculates a hash of the file without decoding it, allowing building zero knowledge proof functionality based on WARP

### Signature

Allows to insert a public key into the file to sign it, and include the Hash of the file in the signature to prevent any modification
