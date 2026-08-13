# Welcome to the Essential Linux Terminal Commands Howto!

## 1. Introduction

This guide is for people who are new to a Linux Terminal and it is designed to assist you with some of the most basic commands that you are likely to regularly need. We have attempted to order the commands listed in the order that you are most likely to need them. The intention of this guide is not to be patronising. If you are used to/experienced in Linux Terminal, this guide is likely to be of little use to you. We have included this guide on the basis that, since we aim to make PRD accessible to people who don't know how to code, it's important to also accommodate their feedback as far as possible in the development of PRD.

Where you see a `#` within an example code block, it means that it's a comment designed to help you in your understanding. It's not part of the command and you're not supposed to put it in terminal! It shouldn't cause any harm though. Anything part of comments is coloured in a lighter grey/gray colour.

Thanks to the wonderful Github implementation of the Markdown language (that this article is written in), you can either read the whole howto, if you'd like to, or you can jump to the relevant section that interests you or where you are looking for a refresher.

As with all of PRD's Howto articles and other documentation, if you feel that something is confusing or missing, please raise an issue in the correct category (just like you can do with bugs and feature requests and we'll do our best to come up with a resolution.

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

What it does: Dumps the entire contents of a file straight onto your screen. Great for quick checks of small configuration files.

Example 6:

```bash
cat config.local.php # would print out the entire contents of `config.local.php` 
# to your terminal screen - presuming that you are in the 
# directory where config.local.php lives.  
```
If you are not in the directory where `config.local.php` lives, you can chain the correct number of `../` 
to your command or use the absolute path.

Example 7:

```bash
cat ../config.local.php # would print out the entire contents of `config.local.php` 
to your terminal screen from one directory below where config.local.php lives.  
```
or

Example 8:

```bash
cat /home/khammondssh2/web/prd/config.local.php # would print out the entire contents 
of `config.local.php` to your terminal screen regardless of where you are at the time you run the command.  
```

