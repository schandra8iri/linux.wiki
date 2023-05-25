Welcome to the linux wiki!


Notes:

1. Shell is a command line interpreter 
2. Terminal, prompt, $ vs #, sudo (Super User Do)
3. Tilde (~) - home path

## Files and Directory 

common directories: 
/ - ROOT, /bin - binary , /etc - config, /home home, /opt optional or 3rd party, /tmp temporary , /usr user related, /var logs etc

Directories are simple containers for files and other directories.
They provide a tree-like structure.

. this directory
.. parent directory
/ directory separator

Try: 

1. print the current directory 
2. list all directory
3. change to some directory 
4. list all file and directory in this directory
5. move back to previous directory

``` 
pwd 
```


Basic commands

pwd : echo $OLDPWD | echo $OLDPWD

ls : ls | ls -l | ls -a | ls -t | ls -tr | ls -R | ls -d |ls -b| ls -ltra

tree: tree | tree -d 

cd : cd . | cd .. | cd /somedir | cd - 
 
mkdir : mkdir | mkdir -p | 


NOTE: space in the name is not a good practice, use hyphen (-) or Underscored (_) instead. CamelCase is also a best practice



rmdir: rmdir | rmdir -p | 

rm:rm | rm -rf | 

NOTE : there is no trash / recycle bin to recover

cat, 

echo, 

man, 

exit/logout/CTrl+D, 

clear, 

which, 

uname -r  


Environment variable: echo $PATH

man cat or cat --help


### List command

ls, ls -l, ls -a, 




### Commands List

ls

cat

cal

uname



