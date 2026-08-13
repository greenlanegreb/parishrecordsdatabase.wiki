# Welcome to the GitHub Howto!

## 1. Introduction

This guide is for people who are new to GitHub and it is designed to assist you with some of the most basic commands that you are likely to regularly need and is written for Linux Terminal Users. If you are also new to Linux Terminal or you would like a refresher, please review our [Linux Howto](https://github.com/greenlanegreb/parishrecordsdatabase/wiki/Howto:-Essential-Linux-Terminal-Commands) before reading this.

We have attempted to order the commands listed in the order that you are most likely to need them. The intention of this guide is not to be patronising. If you are used to/experienced in GitHub, this guide is likely to be of little use to you. We have included this guide on the basis that, since we aim to make PRD accessible to people who don't know how to code, it's important to also accommodate their feedback as far as possible in the development of PRD and also because we intend to actively refer people here both from a future website and from PRD installs.

Where you see a `#` within an example code block, it means that it's a comment designed to help you in your understanding. It's not part of the command and you're not supposed to put it in terminal! It shouldn't cause any harm though. Any part of the code block that is, in fact, a comment, is coloured in a lighter grey/gray colour. We have included a Glossary too to combat techspeak and hopefully translate it into plain English, hopefully this is helpful.

Thanks to the wonderful GitHub implementation of the Markdown language (that this article is written in), you can either read the whole howto, if you'd like to, or you can jump to the relevant section that interests you or where you are looking for a refresher from the "pages" block (that is on the top right of this guide, on a desktop computer using a Web Browser). I'm not sure where it is on a mobile or a tablet device yet!

As with all of PRD's Howto articles and other documentation, if you consider that something is confusing or missing, please check for an existing [issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues), if your issue is not already covered, please [raise a new issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues) by selecting the Documentation Option and we'll do our best to resolve it.

---

## 2. Glossary

### 2.1. Branches

GitHub Branches can be created on the fly and allow for experimentation with code - that experimentation might be to test a fix or an improvement, or the code working in a different way. New branches are also forced in scenarios where the code `Repository` Admin wants to facilitate the wider community providing suggested code fixes or improvements without blindly merging (mixing) the code that works with code that might not. The first branch in a GitHub Repository is nearly always called `Main` and some projects may only have a `Main` branch in their code repository.

---

### 2.2. Branch-and-Review Workflow

Branch-and-Review Workflows are enforced by code `repository` Admins when the Admin wants to facilitate the wider community providing suggested code fixes or improvements without blindly merging (mixing) the code that works with code that might not. When a person contributes a fix or improvement through the code they edit or write, that code must be committed to a new branch, often matching the `Issue` number. GitHub then links together the proposed fix at the time that it is accepted as the result of a `Pull Request` (a PR).

---

### 2.3. Bug

A broken feature on PRD/another program or in some other IT context. A bug, for GitHub's purposes, is a type of `issue`.

---

### 2.4. Main Branch

The `main` branch of a GitHub project is usually the stable version of a project. PRD use the `main` branch on GitHub for the newest stable version of PRD.

---

### 2.5. markdown/.md

Markdown is a computer language that assists with the writing of documents such as this how-to. GitHub uses it's own version of Markdown with some additional functionality (known as extended functionality). Markdown files end with the .md file extension. Examples in our project include [CONTRIBUTING.md](https://github.com/greenlanegreb/parishrecordsdatabase?tab=contributing-ov-file) and [README.md](https://github.com/greenlanegreb/parishrecordsdatabase/blob/main/README.md). The file names don't need to be in capitals, this just makes them stand out! Markdown, more widely, works very closely with HTML, XHTML and CSS and is largely concerned with the presentation of content, such as the content in this how-to, to the person reading this how-to, in this case, that's you!

---

### 2.6. Merge

A `merge` or `merging` is a term used to describe when two branches of a code repository are bought together. You can think of this as mixing or blending them in some sensible fashion to be decided by the admin and often, as in the case of PRD, the wider community of Contributors are welcome to a say in that.

---

### 2.7. Open Source

A perhaps over-simplified explanation of Open Source is code that is provided for free. It may be in parts, it may, when downloaded as part of a wider collection of code (a repository) function as a full piece of software/a full application. You should be aware, it may be broken too or not do what you want. Open Source software, although free, does have rules and you should read the license as to what you can and can't do with the code and where you might need to credit the Copyright holder. PRD, for example, is released under the [MIT License](https://github.com/greenlanegreb/parishrecordsdatabase?tab=MIT-1-ov-file) which means that you must credit the author when you use the code or reuse the code from PRD in another project. Most projects on GitHub will have a LICENSE.md file. The `md` part stands for `markdown` which is a computer language for displaying files like what you are reading now.

Big Businesses, perhaps surprisingly at first, also often write open source code and even upload it to GitHub - some really big names do this. There's a really good reason for this - by sharing it for free, the business not only benefits from publicity and gains good will from the public, they also get more eyes (and minds) to look at their code which helps to identify `bugs` (broken functionality) and security issues. In return for the code being shared for free, the business often benefits from a free fix. You could consider it a code bring-and-share picnic!

---

### 2.8. Pulling

Pulling can mean two different things when we talk about GitHub. The first is when we download a copy of the code from GitHub to use it - in this context, it's pretty much the same as "downloading the code from the GitHub code repository and saving it on your server". You might be looking to use the code as an end user, to play with it and make something new, or to help us fix and improve PRD. Please remember PRD is subject to the MIT license which requires the Founder to be credited - whenever you use code from PRD - but - on this basis, it's free to use although donations are welcome but not forced. AI assistance costs a fortune!

The second way that Pulling can be interpreted, and in this case it's more properly described, as a `Pull Request` or a `PR`. This is where a person helps to fix or build in a feature request or extend an existing feature, because we protect the `main` branch of PRD, each person helping us has to create a branch when they upload code to the PRD repo. In order to let Admin's know that a person has submitted code to help, the person helping us needs to, once they've uploaded the code, submit a `Pull Request`. In this context, it's called a Pull Request from the point of view of the codebase repository admin because the person helping us is requesting for their branch to be merged into the `main` branch which would require the Admin to `pull` it. There's more on all of this below.

---

### 2.9. Pushing

Pushing is the opposite of pulling, in GitHub speak and it applies to people who are helping us to fix [Issues](https://github.com/greenlanegreb/parishrecordsdatabase/issues), people who are building new features or extending existing features. In order for the code they've written to fix or improve PRD to actually leave their computer in the first place, they have to `push` it to us. They then submit a `Pull Request`. There's more on all of this below.

---

### 2.10. Regressing/Regression

A regression is not dissimilar to what it would mean in standard English. It's generally when code is introduced that is intended to fix or improve something but in fact it introduces more problems at the same time. The affected functionality is considered to have regressed or to be a regression. Attempting to avoid regressions is seen within the PRD community as a mark of mutual respect to all of those who have donated their time and to each other and it is one of the major reasons why anybody `pushing` code to PRD must create their own branch and create a `Pull Request` (A PR). Sometimes regressions are unavoidable and trigger other tasks needing to be undertaken, usually owing to some kind of incompatability between one or more pieces of code and another piece or set of code.

---

### 2.11. Repository

A place where code is stored - GitHub is one such place that houses repositories. A Repository is like a house for your family, except that it is a house for your code. GitHub is like a street with many houses (repositories) on it with some extra bells and whistles to help people to work together, for example, you'll see links on the GitHub website for Discussions, Projects, Wiki (where you are likely to be right now) and some other tools too in the GitHub website menu.

---

### 2.12. Stack Traces

A Stack Trace is a fancy term for one or more paragraphs of text that PRD generates and places in /logs/error_structured.php to record what happened at the time PRD crashed. It tells people that help develop PRD what went wrong and about how PRD interpreted what the end user tried to do. We can use this to fix problems and it's super-helpful to provide it. You only get stack trace, as an end-user, when PRD totally crashes, sometimes something might not work very well but it doesn't crash. In that case, there'll be no stack trace to provide. If you get an error 500 (PHP Server Side Error) or a 405 (Method not Allowed) these typically will record. You can find them, presuming that you can access the Admin -> Site Settings area within PRD when visiting from a browser, within the Site Settings Area under the Error Log tab. Each error generates a unique ID and this can be used to lookup the error. Each error can be expanded to obtain more information. 

If PRD crashes and it no longer looks like PRD at all, then PRD has failed to start. In this case, the stack trace would not come from the PRD log but it would instead come from your own server's error log. In either case, providing it is super helpful when filing a bug report. Your web host can tell you more about how to obtain a copy of the error when it writes to the server's own error log in the rare event that PRD totally crashes.

### 2.13. Wiki

A Wiki is the same as a Knowledgebase/Help/Guides Section - think Wikipedia, for example.

---

## 3. Where am I and What is this GitHub thingymajingy?

Presuming you're reading this in a website browser (and not from your terminal) you are sitting at `github.com`. At the time that I am writing this, aside from it being very easy to accidentally and repeatedly type "hithub.com" (wouldn't that be amusing), it is a brilliant, if not necessarily complicated way of backing up code and for people interested in programming to work on projects together in a structured format - with some house rules. 

GitHub helps, under the bonnet, with making sure the "house rules" are followed. It also keeps track, when used properly, of different versions of a `repository` and allows for the creation of different versions of a piece of software/an app. GitHub calls these different versions `branches`. The `main` branch is usually the most stable. Not all projects use branches and branches may come and go but `main` should always exist - unless nobody works on the `repository` anymore and then the code may be obsolete and archived. GitHub also helps us to back out of mistakes we might make and allows us to experiment without `regressing` (going backwards and breaking more stuff) - we can just reset a file to how it was in the previous version or even the whole codebase. 

You can play around with our code too and make it into what you want - just please don't change it into something different from PRD and push it back up to us (you'd need to create your own GitHub repo for that!) - otherwise we'll become Moggycode instead of PRD and we like PRD - so we only want to improve it - not replace it! Using our code, even in part, requires you to observe our [MIT License](https://github.com/greenlanegreb/parishrecordsdatabase?tab=MIT-1-ov-file) and always credit the founder as the copyright holder. It takes time to write this stuff for free yaknow!

You can throw suggested code at us though - when you intend to - you do this by `pushing`. We talk more about that process below.

If you're totally new to this, you may just be here to report a problem with PRD or to request a new or extended feature. In that case, you'll only need to know about the [Issues](https://github.com/greenlanegreb/parishrecordsdatabase/issues) section of GitHub (you can see that at the top in a website browser whilst visiting the github.com website and clicking on the Parish Records Database Repository). We have a separate helpful guide for [Filing Bugs](https://github.com/greenlanegreb/parishrecordsdatabase/wiki/Howto:-Reporting-a-Bug) and Feature Requests. 

You may fancy having a go at helping fix a type of GitHub issue called a `bug` - perhaps with some help from AI and you might be inspired to learn a bit of coding as you do it. We warn you, it's not for the faint hearted. We'd super appreciate it even if people who can't yet code would simply take the time to learn how to give us `stack traces` - that's entries from an error log when things go wrong. They help us loads with fixing issues.

The PRD project welcomes people who can't code. We just try to put some processes in place to bridge the gap between people who don't know how to code and people that do to make their lives easier. You can find out about those processes both here in this article and through the wider PRD Wiki that we prefer to call our Knowledgebase.

---

## 4. Setting up GitHub in your Terminal

4.1. Before you can type `git pull` or `git push` and it work, your server needs to know where online to look. You can do this as follows:

<br><br>

**4.2. Create an Empty Directory where you want PRD to run from.**

You can do this by using the Linux `mkdir` command from a public-facing website directory, followed by a name of your choice for the directory. For example: 

<br>

Example 1: 

```bash
mkdir prd
```
<br><br>

**4.3. `cd` into the Empty Directory that You've Just Created**

please make sure you `cd` into your intended directory.**

<br>

Example 2: 

```bash
cd prd
```
<br><br>

**4.4. Cloning (Downloading the whole house for the first time)**

If you are setting up PRD on your server or local computer for the very first time, you "clone" the repository. This downloads the code and automatically links your terminal to the official GitHub project all in one go. You do this by running, **from an empty directory where you want PRD to run from**:

<br>

Example 3: 

<br>

```bash
git clone https://github.com/greenlanegreb/parishrecordsdatabase.git
```
<br><br>

_Once you run git clone, it creates a folder on your computer, steps inside it, and silently memorizes that this folder is permanently connected to our GitHub page. That connection is what Git calls origin._

<br>

**4.5. Checking your connection with `git remote`**
If you already have the folder on your computer and want to double-check that your terminal is pointing at the right place, you can ask it:

<br>

Example 4: 

```bash
git remote -v
```
<br><br>

_This will print out the web addresses your computer is linked to, proving that when you eventually type git pull or git push origin, it knows precisely where to send or fetch the data._
<br><br>

**4.6. Do You Want to Help Fix Bugs or Provide Code for New or Extended Features?**

If you just want to download PRD and use it, you don't need to read the rest of this section. However, if you want to provide us with code to fix bugs or to provide new features or extend features, you'll need to perform a few extra steps. 

<br>

**4.7. For Code Contributors Only - You'll Need an Access Token or an SSH Key First**

When you run your `git push` command, GitHub will prompt you to log in or authenticate. This is usually done using one of two methods:

<br>

4.7.1. A Personal Access Token (PAT): Think of this like a temporary, secure password you generate on the GitHub website and paste into your terminal instead of your normal account password.

**or**

4.7.2. An SSH Key: A secure digital handshake set up between your computer and GitHub so you don't have to type a password at all.

<br>

**4.8. Option 1 - Personal Access Token (PAT) — Recommended for Beginners**

A Personal Access Token is essentially a secure, temporary password that you generate on the GitHub website to act as a bridge for your terminal. Here is how to create and use one:

4.8.1. Please go to GitHub in your browser: 

4.8.2. Please log into your GitHub account, 

4.8.3. Please click your profile picture in the top-right corner, and go to Settings

4.8.4. Next, please find `Developer Settings`: Scroll all the way down the left-hand sidebar to the bottom and click on Developer settings.

4.8.5. *Generate a Token:* Click on `Personal Access Tokens` -> `Tokens (classic)` -> `Generate new token (classic)`.

4.8.6. *Please give the Token a Name & Permissions:* Please type a quick note in the "Note" box (e.g. `PRD Terminal Access`). Scroll down and check the box next to repo (this gives the token permission to read and write your code repositories).

4.8.7. *Generate & Copy:* Please scroll to the very bottom and click Generate token. GitHub will show you a long string of letters and numbers. Please copy this token immediately and paste it somewhere safe (like a temporary text file), because GitHub won't show it to you again!

4.8.8. *Use it in your Linux Terminal:* The next time your Terminal asks for your password when you run git push, please paste your Personal Access Token instead of your normal password. 

_Note: Depending on your Terminal, when you paste it, the characters might look invisible —that is normal security behavior! Just paste it and hit Enter._

<br>

**4.9. Option 2 - Personal Access Token (PAT) — Recommended for Beginners**

If you plan on doing a lot of coding and don't want to copy-paste tokens every time you push, you can set up an SSH key. This creates a secure, permanent digital handshake between your specific computer and your GitHub account so you never have to type a password again.

<br>

4.9.1. Please Generate a new SSH key: Please run this command in your terminal **(replacing the placeholder Email Address with your own)**:

Example 5: 

```bash
ssh-keygen -t ed25519 -f ~/.ssh/my_github_key -c "your-email@example.com"
```
<br><br>

_Please just hit Enter through all the prompts to accept the default settings._

4.9.2. Please Copy your key: You can print your new public key to your terminal screen by running:

Example 6: 

```bash
cat ~/.ssh/my_github_key.pub
```
<br><br>

4.9.3. You now need to set this up. Please run: 

<br>

Example 7: 

```bash
nano ~/.ssh/config
```

<br><br>

4.9.4. Please paste this inside: 

<br>

Example 8: 

```bash
Host github.com
  IdentityFile ~/.ssh/my_github_key
```
<br><br>

4.9.5. Save and exit by pressing `Ctrl+O` on your keyboard, (That's O for Oscar), next please hit `Enter` on your keyboard, then press `Ctrl+X)` on your keyboard.

4.9.6. Please highlight and copy the entire block of text that appears on your screen.

4.9.7. Add it to GitHub:

4.9.7.1. Please go back to GitHub in your browser -> Settings -> SSH and GPG keys (on the left sidebar from a Desktop Website Browser).

4.9.7.2. Please click `New SSH key`.

4.9.7.3. Please give the New SSH key a title (e.g. My Laptop), paste your copied text into the "Key" box, and please click `Add SSH key`.

Once that is done, your computer and GitHub are officially paired up. Your Terminal will handle authentication silently behind the scenes every single time you push!

---

## 5. `git pull` — Download and Update Changes

What it does: `git pull` downloads the latest updates (code fixes, documentation updates, or bug patches) from the main remote repository (like GitHub) and automatically merges them into the files on your current local machine or server, letter by letter, file by file and cleverly makes sure the order of directories is replicated from GitHub, on your server. You can do:

Example 9: 

```bash
git pull
```
<br><br>

_This tells Git: "Check online for any new updates that the team has made, and update my current directory to match."_

It's always a good habit to run a git pull before you start looking into a bug or making changes, just to ensure you are looking at the most up-to-date version of the code!

---

## 6. `git push` — How to Push Your Changes

_This section applies to how PRD handles code from people who like to help by uploading fixes and/or code new or extended features. You may see other ways of working on GitHub more widely_

6.1. Because we protect our main production code to keep PRD stable, in the same way as many Project Maintainers do, non-admins cannot push changes directly to the main branch. Instead, we use a safe `branch-and-review` workflow. This means we get to review any suggested code before it's accepted and released to the general public through being `merged` (mixed/combined) into the `main` branch. This helps us to keep the quality of code high including avoiding introducing broken code or insecure code. We have a separate page covering our standards - CONTRIBUTING.md.

6.2. When you have coded a fix or want to submit your feature/expanded feature, here is the exact process to follow:

<br>

**Step 1: Make sure you are on your own branch**

Before you push anything, you want to make sure you aren't accidentally trying to push to main. You should be working on your own dedicated branch. Your own dedicated branch should match the ID of the bug or feature request/extension. For example, since all bugs and feature requests are considered to be `issues` by GitHub, each `issue` gets its own ID. If there is no issue or feature request and matching ID, please create one first by raising a new issue and selecting the appropriate type of issue. To make sure you are on your own branch, you can do, in the case of issue 42:
 
<br><br>

Example 10: 

```bash
git checkout -b fix-issue-42
```
<br><br>

_This keeps everything super organized, helps the team instantly connect your code back to the bug report, and lets GitHub automatically link your work to the right ticket!_

<br><br>

**Step 2: Push your branch to GitHub**

Once you have saved and committed your changes locally, you push your specific branch up to GitHub using this command:

<br><br>

Example 11: 

```bash
git push origin fix-issue-42
```
<br><br>

_This takes your local branch and uploads an exact copy of it up to GitHub._

What `origin` means: This is just GitHub's nickname on your computer for the main online repository.

<br><br>

**Step 3 - Open your Pull Request (Do a PR Request)**

The language gets a little bit confusing here because you might be asking: "Wait, but isn't pulling for me downloading, not saving/uploading?" - `Pull` - in this step - is called `Pull`, from the point of view of the Admin because you are effectively asking the Admin to pull your branch into the `main` branch (the existing code). If you don't do Step 3, the PRD community will never be aware of your fix. It just sits there in limbo annoying you with a friendly message at github.com that you might like to actually do this Step 3, forevermore.

**Once your terminal tells you the push from Step 2 was successful, please head over to github.com in your web browser and:**

3.1. Navigate to the PRD repository page.

3.2. GitHub will usually display a bright yellow or green banner at the top saying something like: "Your-branch-name had recent pushes less than a minute ago."

3.3 Click the green "Compare & pull request" button.

3.4. Add a quick note explaining what bug you fixed or what changes you made, and click "Create pull request".

_This notifies the team, allows everyone to review your code safely, and lets an Admin merge (mix) it into the `main` branch (the original code) once everything looks good!_

---

