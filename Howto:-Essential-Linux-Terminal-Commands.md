# Welcome to the Essential Linux Terminal Commands Howto!

## 1. Introduction

This guide is for people who are new to a Linux Terminal and it is designed to assist you with some of the most basic commands that you are likely to regularly need. We have attempted to order the commands listed in the order that you are most likely to need them. The intention of this guide is not to be patronising. If you are used to/experienced in Linux Terminal, this guide is likely to be of little use to you. We have included this guide on the basis that, since we aim to make PRD accessible to people who don't know how to code, it's important to also accommodate their feedback as far as possible in the development of PRD.

Where you see a `#` within an example code block, it means that it's a comment designed to help you in your understanding. It's not part of the command and you're not supposed to put it in terminal! It shouldn't cause any harm though. Anything part of comments is coloured in a lighter grey/gray colour.

Thanks to the wonderful Github implementation of the Markdown language (that this article is written in), you can either read the whole howto, if you'd like to, or you can jump to the relevant section that interests you or where you are looking for a refresher from the "pages" block (that is on the top right of this guide, on a desktop computer using a Web Browser). I'm not sure where it is on a mobile or a tablet device yet!

As with all of PRD's Howto articles and other documentation, if you consider that something is confusing or missing, please check for an existing [issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues), if your issue is not already covered, please [raise a new issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues) by selecting the Documentation Option and we'll do our best to resolve it.

---

## 2. `cd` - Change Directory

Example 1 - 3 (choose): 

```bash
cd /home/khammondssh2/web/prd
cd ..  # Moves you one directories **up**
cd ../.. # Moves you **up** two directories etc.
```

_In this example, please note the leading slash `/` - This is known as an **absolute** (full) path as it does not matter where you are when you use it. It's very important to remember that there is a space between `cd` and where you want to go_

2.1. When you want to move into a folder that is directly inside your current location, you do not need to use a starting (leading) slash (/) at the beginning as you can see below.

Example 4: 

```bash
cd home/khammondssh2/web/prd
```

_this would be perfectly acceptable if home is inside your current location but it won't work otherwise. it's also known as a **relative** path._

Bonus Point: you can use the idea of relative and absolute paths to run commands and run operations on files too!

---

## 3. `pwd` - Print Working Directory

Example 5: 

```bash
pwd
# prints (displays in terminal) where you are in your Linux terminal at the precise moment you run it.
```

## 4. `cat` - Concatenate & Display Files

What it does: Dumps the entire contents of a file straight onto your screen. Great for quick checks of small configuration files. Want to do it with a big file? Sure, you can, but we've got you covered in the Cat and Grep section, further down!

Example 6:

```bash
cat config.local.php 
```

_This would print out the entire contents of `config.local.php` to your terminal screen - presuming that you are in the directory where config.local.php lives._  

If you are not in the directory where `config.local.php` lives, you can chain the correct number of `../` 
to your command or use the absolute path. One `../` per directory you want to go up to reach the file and where it actually lives.

Example 7:

```bash
cat ../config.local.php
```
_This would print the `config.local.php to your terminal screen when run from one directory below where config.local.php lives._

**or**

Example 8:

```bash
cat /home/khammondssh2/web/prd/config.local.php
``` 

_This would print out the entire contents of `config.local.php` to your terminal screen regardless of where you are at the time you run the command because it uses the *absolute* (full) path._

---

## 5. `ls` - List Directory Contents

What it does: Shows you what files and folders are in your current location.

Example 9:

```bash
ls
``` 

_This would list out *non-hidden* files in the directory where you are currently sitting._

You could also do: 

Example 10:

```bash
ls ../
``` 

_This would list out *non-hidden* files in the directory one above where you are currently sitting. You could use multiple `../`, for example `../../../` to `ls` out the directory three directories above where you are sitting, presuming that one exists!_

You could also do:

Example 11:

```bash
ls /home/khammondssh2/web/prd/
``` 
_This would list out *non-hidden* files in the exact directory you want to list out contents for without you having to `cd` (change directory) there first._

if you **want to list out hidden files too**, for example including the file`.gitignore`, you can do:

Example 12:

```bash
ls -al
``` 
_This would list out **hidden and non-hidden** files. You can use `ls -al` in any of the examples in this section instead of just using `ls`._

----

## 6. `grep` - Search Inside Files

What it does: Hunts for a specific keyword or error code inside files.

Example 13:

```bash
grep "database" error_structured.log
``` 

_This grep command would find every line containing the word "database" (in small case) within the file error_structured.log. It wouldn't find "Database" though because that has a Capital D._

To Deal with case sensitivity, we can use the `-i` flag and this turns off case matching and would therefore find "Database" and "database" within the file...

Example 14:

```bash
grep -i "database" error_structured.log
``` 

As always, we can run a command from a different directory within the Linux Terminal. Here's some further examples: 

Example 15:

```bash
grep -i "database" ../../logs/error_structured.log
``` 

_This would find lines with the word "database" or "Database" within the `error_structured.log` file that lives two directories above where you are running the command._

**or** 

Example 16:

```bash
grep -i "database" /home/khammondssh2/web/prd/logs/error_structured.log
``` 

_This would find lines with the word "database" or "Database" within the error_structured.log file, that lives within `/logs` when run from any directory._

---

What if I want Context? 

If you want to print lines before and after the target search term, you can do the following: 

Example 17:

```bash
grep -Ci 10 "database" /home/khammondssh2/web/prd/logs/error_structured.log
``` 

_This would allow you to grep for "Database" or "database" and print 10 lines before and after. Please adjust to suit. Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual._

**What if I want the Line Number where my search word(s) appear?** 

We can use 'grep -n' for this. For example: 

Example 18:

```bash
grep -n "database" /home/khammondssh2/web/prd/logs/error_structured.log
``` 

**What if I want to search without knowing the name of the file?**

If you want to search for instances of a particular word or phrase, without knowing the actual file name(s) where it occurs, we can use `grep -r`

`grep -r` will search not only files below where you run the command from but it will search files in nested directories. 

For example: 

If our directory structure looked like this: 

Example 19a

```bash
| prd root
|| database
|||database_connection.php
``` 
and we ran (from our prd root) (presuming that the phrase `"database"` was in the file `database_connection.php`)

Example 19b

```bash
grep -r "database" .
```
It would return the line and the file database_connection.php without us having provided the file name. The ` . ` (dot) on the end is best practice (it means "start at the current directory") but most Linux systems will allow you to omit it and default to the same without the dot. As always, **spacing and whether upper or lower case is important.**

**What if I want to use a Combination of All of the Above? 

I hear you ask:

_For example, what if I want to search recursively `-r`, ignore case `-i`, show line numbers `-n`, and include 3 lines of context `-C 3` starting from my current directory? `.`?_

The real power of grep comes when you start mixing and matching options. You don't have to use flags individually; you can combine them into a single command. This is described as `chaining` or `stacking`.

Example 20

```bash
grep -rinC 3 "database" .
```

This:

 1 - Greps (filters) for the phrase `"database"`
 2 - Searches case insensitive (that's the `i` (for insensitive) there)
 3 - Returns the line number (that's the `n` (for number) there)
 4.- Returns 3 lines of context (that's the `C` there - you can do whatever number).

We put flags with parameters such as the `C` (for context) requiring a specification of how many lines (3) at the end. If there are no addition parameters, we can technically chain the letters in any order.

But then, I hear you ask: 

_I've got two flags and they both require parameters"_

That's OK. The best way of addressing that is to think of it this way: 

_"Flags and their buddies (parameters) have to stay together._

We haven't covered `grep -A` and `grep -B` but we'll use them in this example (they mean Before and After and they need to be capital letters too by the way and they are an alternative to `grep -C`!) In this example, we want less above and more below by _x_ number of lines.

Example 21

```bash
grep -B 2 -A 4 "database" error_structured.log
```

_This would print out 2 lines before the line where our `"database"` search term appears and 4 lines below. Both `-B` and `-A` require a number of lines that you want to be specified (the parameters)._ 

---

## 7. `tail` and `head` - Print the end or the beginning of a file to your screen

This is particularly useful for log files as you can specify how many lines you want to print out. Log files typically add on their latest entry to the end of the same log file - unless they rotate, zip up the old one and create a new one to save space.

Example 22:

```bash
tail -50 error_structured.log
``` 

_Prints out the last 50 lines, counting from the bottom of the file, for `error_structured.log`._ 

To do the same, counting from the top and printing out a number of lines at the top (rather than the bottom of the file), you can do:

Example 23:

```bash
head -50 error_structured.log
``` 

_Prints out the first 50 lines, counting from the top of the file, for `error_structured.log`. Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual._

---

## 8. `less` - Scrollable File Viewer

What it does: Opens large files (like big log files) page-by-page so you don't flood your screen.

Example 24: 

```bash
less error_structured.log
``` 
_You can use up/down arrows on your keyboard to scroll - to exit, hit the q key on your keyboard. Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual._

---

## 9. `nano` - File Editor

What it does: Opens files for editing in an easy to use format.

Example 25: 

```bash
nano index.php
``` 

_This would open the file `index.php` for editing. Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual._

You can use: 

`ctrl` and `O` pressed together (capital letter O for Oscar) - Write Out (save) - followed by the process at the bottom of your terminal screen.

`ctrl` and `w` pressed together (small case w) - Where Is (Search in document) - followed by the process at the bottom of your terminal screen.

`ctrl` and `x` press togther (small case x) - Close. Nano will ask you if you deliberately intend to lose changes.

`ESC` - Escape, usually gets you out of trouble!

Where you see `^` in Nano, this means press `ctrl`, on your keyboard at the same time as the corresponding letter for the function described at the bottom of Nano.

You can open files in Nano at precise line numbers. This is very useful when an error tells you the line number. Logs entries often provide line numbers in the following format `index.php:19` - this would mean line 19 of index.php. You can then: 

Example 26: 

```bash
nano +19 index.php
``` 

_This would open `index.php` with the cursor flashing at line 19. Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual across any Nano command._

---

## 10. `sed` - Stream Editor - (Quick Viewing & Filtering)

While grep is great for finding specific words, sed is a powerful tool for editing or filtering text streams on the fly. For tracking bugs, one of its most useful tricks is printing a specific range of line numbers from a file (like isolating a stack trace or an error block).

Example: Print a Specific Line Range
If an error log points you to lines 50 through 75 in a file, you can use sed to view only those lines without opening the whole file:

Example 27:

```bash
sed -n '50,75p' logs/error_structured.log
``` 

What the flags mean:

`-n:` tells `sed` to stay quiet by default (don't print the whole file).

'50,75p': Tells it to print only lines 50 through 75.

Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual across any command.

---

## 11. `mkdir` - Make Directory

If you need to make a new directory, you can use `mkdir`. 

Example 28:

```bash
mkdir mynewdirectoryname
``` 

This would create a new directory called `mynewdirectoryname` wherever you run the command. if you wanted to create a number of new directories at the same time, inside each other, for example `mynewdirectoryname/directoryinside` you can do: 

Example 29:

```bash
mkdir -p mynewdirectoryname/directoryinside
``` 
the -p flag stands for `path`. 

Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual across any command.

---

## 12. `touch` - Create a Blank File

Sometimes you may need to create an empty file. To do this, we can create it simply by doing: 

Example 30: 

```bash
touch myfile.php
```

_This would create an empty file called myfile.php._

Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual across any command.

---

## 13. `cp` - Copy

Sometimes you may need to Copy a file or a directory. This can be useful if your not sure about an edit and you want to be able to create a backup and revert your changes later. You can use it for a file like this: 

Example 31: 

```bash
cp myfile.php myfile.php.bk
```

_This would create a copy of myfile.php called myfile.php.bk in the same directory as where you run the command. You could later delete your changes and rename your backup file to revert your changes. We have more information about deleting, renaming and moving files and directories later._

Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual across any command but care should be taken when undertaking file operations such as cp, rm etc.

To `cp` (copy) a directory you can do: 

Example 32: 

```bash
cp -r mydirectory mydirectory.bk
```

_This would create a copy of the directory mydirectory called mydirectory.bk in the same directory as where you run the command. You could later delete your changes and rename your backup directory to revert your changes. We have more information about deleting, renaming and moving files and directories later._

If you would like to cp a file or a directory and you would like the copy to live elsewhere, you would provide the full or relative path within the second part of the command, presuming you are working from the directory where the file or directory lives. 

For example:

Example 33: 

```bash
cp -r myfile newdirectory/myfile.bk
```

or

Example 34: 

```bash
cp -r mydirectory newdirectory
```
_This would copy `mydirectory`, and everything in it, (owing to the `-r` command), to a directory inside `newdirectory`._

Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual across any command. If you wanted to perform a copy from outside of the directory where the file or directory you are working on lives, you need to take extra care. To target the file or directory that you want to copy, from outside of the directory where the file or directory lives, you'd want to alter the first part of the command (before the space) by adding the path at the start, followed by the file, if you are copying a file.

---

## 14. `mv` - Move or Rename Files & Directories

If you want to move a file you can do 

Example 35: 

```bash
mv old_filename.log new_filename.log
```
_This takes old_filename.log and renames it instantly to new_filename.log right where it lives._ You can combine this with a specific new path in order to have the file live in a new place._

Example 36: 

```bash
mv old_filename.log newdirectory/new_filename.log
```

_This takes old_filename.log and renames it instantly to new_filename.log but also moves it to a directory called `newdirectory` within the directory where `old_filename.log` used to live._

Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual across any command but particular care must be taken here, particularly if you are using an absolute path to reach a file or a directory **and** you are moving and/or renaming the file or directory at the same time. Crucially - the first part of the command would be the path to the old file, the second part is the path to the new file. If you are not moving the file, you don't need to provide the path for the second part of the command. If you are renaming the file within the directory you are working in, you don't need a path for either part of the command.

If you want to rename a directory, it works in exactly the same way. We never use `-r` (recursive) with `mv` (move) like we use `r` when we copy or delete.

---

## 15. `rm` - Delete a File or Directory - Use Extreme Caution

Sometimes you may need to delete a file. Please always be very cautious when doing so as you may not be able to recover the file later. You can do: 

Example 37: 

```bash
rm myfile.php
```

_This will irreversibly delete myfile.php and you won't be able to get the file back. Please be very careful._

If you want to `rm` (delete) a directory, you can do: 

Example 38:

```bash
rm -r mydirectory
```
_This will irreversibly delete mydirectory and everything inside it including other directories. It used the `-r` flag which stands for `recursive` - you won't be able to get the directory back. Please be very careful._

Sometimes, files and directories have to be force-deleted. We would recommend that if you not experienced you take advice from somebody with more experience before ever contemplating running this command. We have provided it for completeness, however. You would do: 

Example 39:

```bash
rm -rf mydirectory
```

_This will irreversibly delete mydirectory and everything inside it including other directories - and you won't be able to get the directory back. Please be very careful. It used the `f` flag which stands for `force`_

or 

Example 40:

```bash
rm -f myfile.php
```
Of course, you can also work with paths in a relative or an absolute format or use any number of `../` as usual across any command.

---

