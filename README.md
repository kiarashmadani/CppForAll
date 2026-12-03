# Git and GitHub: A Beginner's Guide

**English** | [فارسی](README-fa.md)

## 1. Imagine Having a Time Machine for Your Work

Think about some situations in everyday life.

### Example 1: Working on a University Assignment

Imagine you are writing a university assignment. You start with a file named:

- `assignment.docx`

After a few hours, you make some changes. You are not sure whether the new version is better, so you save another copy:

- `assignment_final.docx`

Then you make more changes:

- `assignment_final_new.docx`
- `assignment_final_revised.docx`
- `assignment_final_revised_2.docx`

Eventually, you have several files, and you cannot remember which one contains the best version.

Wouldn't it be useful if you could save every important version of your work, give each version a description, and return to an earlier version whenever you wanted?

### Example 2: Planning a Trip with Friends

Imagine that you and your friends are planning a trip.

You create a document containing:
- The destination
- The travel dates
- The transportation method
- The estimated budget
- The places you want to visit

Your friends suggest changes. You update the document several times.

After a while, someone asks:

"Wait! What was our original destination?"

Or:

"How much was the budget before we changed it?"

It would be helpful to know exactly what changed and when it changed.

### Example 3: Designing a Product

Imagine that you are designing a new product.

You create an initial design, then improve it several times. Some changes are successful, but others make the design worse.

You want to keep track of every important version so that you can compare them and return to an earlier design if necessary.

## 2. What Is Git?

**Git is a tool that helps you manage different versions of your work.**

Think of Git as a time machine for your files.

It allows you to:

- Save important versions of your work.
- Write a short description for every saved version.
- See what has changed between versions.
- Review your previous versions.
- Return to an earlier version if necessary.

Each saved version is called a **commit**.

For example, you might save three versions of your university assignment:

1. First version: Created the assignment.
2. Second version: Added the introduction and main sections.
3. Third version: Corrected mistakes and completed the assignment.

Git keeps track of these versions so you don't have to manage dozens of files manually.

## 3. What Is GitHub?

Git and GitHub are not the same thing.

- **Git** is the tool that manages versions of your work on your computer.
- **GitHub** is an online platform where you can store your Git projects and share them with other people.

Imagine that Git is a notebook where you record every important version of your work.

GitHub is an online place where you can keep a copy of that notebook.

Using GitHub, you can:
- Keep your projects online.
- Access your projects from different computers.
- Share your work with other people.
- Collaborate with friends or teammates.
- Keep an online backup of your work.

**An important point:** You can use Git without GitHub. However, GitHub is very useful when you want to share your work or store it online.

## 4. Installing Git

Git is available for Windows, macOS, and Linux.

### Windows

1. Visit the official Git website: https://git-scm.com/
2. Download the Windows installer.
3. Run the installer.
4. You can usually keep the default installation options.
5. After installation, open **Git Bash** from the Start Menu.

Git Bash is a terminal where you can enter Git commands.

To check whether Git is installed, type:

```bash
git --version
```

If Git is installed correctly, you should see its version.

### macOS

You can install Git using Apple's Command Line Tools.

Open the Terminal application and enter:

```bash
xcode-select --install
```

Follow the installation instructions.

You can also install Git using Homebrew:

```bash
brew install git
```

To check the installation:

```bash
git --version
```

### Linux

On Ubuntu or Debian-based distributions, open the terminal and enter:

```bash
sudo apt update
sudo apt install git
```

On Fedora:

```bash
sudo dnf install git
```

On Arch Linux:

```bash
sudo pacman -S git
```

To check the installation:

```bash
git --version
```

## 5. Your First Git Commands

Before using Git, let's understand a few basic commands.

### `git init`

This command tells Git to start tracking a folder.

For example, imagine you have a folder called `my-project`.

Open the terminal inside that folder and enter:

```bash
git init
```

Now Git is ready to track changes in this folder.

### `git status`

This command shows the current condition of your project.

For example, it can tell you:
- Which files have been changed.
- Which files are new.
- Which changes are ready to be saved.
- Whether there is anything new to commit.

Use it whenever you want to understand what is happening in your project.

```bash
git status
```

### `git add`

Before saving a new version, you need to tell Git which changes you want to include.

This is what `git add` does.

For example:

```bash
git add assignment.docx
```

This prepares the file to be included in your next commit.

If you want to prepare all changed files, you can use:

```bash
git add .
```

### `git commit`

A commit is a saved version of your project.

After using `git add`, you can create a commit:

```bash
git commit -m "Create the first version"
```

The text inside quotation marks is a short description of the changes.

For example:

```bash
git commit -m "Add the introduction"
```

A good commit message explains what you changed.

### `git log`

This command shows the history of your saved versions.

```bash
git log --oneline
```

You can see the commits you have created, along with their descriptions.

### `git diff`

This command helps you see what has changed since your last saved version.

```bash
git diff
```

For example, if you change the budget in a text file, `git diff` can show you the old value and the new value.

## 6. Connecting Git to GitHub

So far, everything has happened on your computer.

Now let's connect your local project to GitHub.

### Step 1: Create a GitHub Account

Visit:

https://github.com/

Create an account if you do not already have one.

### Step 2: Create a New Repository

A **repository** (often called a repo) is a place where your project is stored and tracked by Git.

1. Log in to GitHub.
2. Click the **New repository** button.
3. Choose a name for your repository.
4. You can make it public or private.
5. Click **Create repository**.

GitHub will show you a repository address. It usually looks like this:

```text
https://github.com/USERNAME/REPOSITORY_NAME.git
```

Copy this address.

### Step 3: Connect Your Local Project

Open the terminal inside your project folder.

Enter:

```bash
git remote add origin REPOSITORY_URL
```

Replace `REPOSITORY_URL` with the address you copied from GitHub.

This command connects your local project to the online repository.

You only need to do this once for a project.

### Step 4: Upload Your Project

Enter:

```bash
git branch -M main
```

This sets the name of the main line of work to `main`. You do not need to understand the details of this command for now.

Now upload your project:

```bash
git push -u origin main
```

Your project and its saved commits will be uploaded to GitHub.

## 7. Other Important Commands

### `git push`

Whenever you create new commits on your computer and want to upload them to GitHub, use:

```bash
git push
```

Think of it as sending your latest saved work to GitHub.

### `git pull`

Imagine that your project is stored on GitHub and someone has made changes to it online.

You want to receive those changes on your computer.

Use:

```bash
git pull
```

This downloads the latest changes from GitHub and updates your local project.

### `git clone`

Imagine that your friend has a project on GitHub and you want to get a copy of it.

You do not need to create the project folder yourself.

Use:

```bash
git clone REPOSITORY_URL
```

Git will download the project and its version history to your computer.

## 8. The Basic Git Workflow

Now that you know the main commands, let's put them together.

Whenever you work on a project, you will usually follow this process:

1. **Edit:** Make changes to your files.
2. **Check:** See what has changed.

   ```bash
   git status
   ```

3. **Review:** Check the details of your changes if necessary.

   ```bash
   git diff
   ```

4. **Prepare:** Select the changes you want to save.

   ```bash
   git add .
   ```

5. **Save:** Create a new version.

   ```bash
   git commit -m "Describe your changes"
   ```

6. **Upload:** Send your commits to GitHub.

   ```bash
   git push
   ```

If someone else has updated the online project, you can first receive their changes:

```bash
git pull
```

The basic workflow is:

**Edit → Status → Diff → Add → Commit → Push**

---

# 9. Student Project: Plan a Trip with Git and GitHub

Now it is your turn!

In this project, you will use Git and GitHub to manage a simple trip plan.

You do not need any programming knowledge. You only need to create and edit a text file.

## Project Goal

Imagine that you and your university friends are planning a trip.

You will create a document, make several changes to it, save different versions using Git, and finally upload your project to GitHub.

By the end, you should have a GitHub repository containing your trip plan and its version history.

## Part 1: Create Your Project

1. Create a folder named:

   `university-trip`

2. Open a terminal inside this folder.

3. Initialize Git:

   ```bash
   git init
   ```

4. Create a text file named:

   `trip-plan.txt`

5. Write your initial trip plan. Include:
   - Destination
   - Travel dates
   - Transportation method
   - Estimated budget
   - Names of at least two places you want to visit

## Part 2: Check and Save Your First Version

1. Check the current status:

   ```bash
   git status
   ```

2. Find out which file Git has detected as new.

3. Add the file:

   ```bash
   git add trip-plan.txt
   ```

4. Check the status again:

   ```bash
   git status
   ```

5. Save your first version:

   ```bash
   git commit -m "Create initial trip plan"
   ```

**Challenge:** Why did Git show the file as untracked before you added it?

## Part 3: Make Changes and Compare Versions

Now imagine that your friends have suggested some changes.

1. Open `trip-plan.txt`.
2. Change the destination.
3. Change the transportation method.
4. Add at least two new activities to your plan.
5. Save the file.

Now use:

```bash
git status
```

What does Git tell you?

Next, enter:

```bash
git diff
```

**Challenge:** Can you identify the changes you made compared with your previous saved version?

Now save these changes:

```bash
git add .
git commit -m "Update destination and activities"
```

## Part 4: Create Another Version

Your friends have agreed on a new budget.

1. Open `trip-plan.txt`.
2. Change the estimated budget.
3. Save the file.
4. Check the changes:

   ```bash
   git diff
   ```

5. Add and commit the changes:

   ```bash
   git add .
   git commit -m "Update trip budget"
   ```

Now check your version history:

```bash
git log --oneline
```

**Challenge:** How many commits have you created? Can you identify what changed in each version from its commit message?

## Part 5: Upload Your Project to GitHub

Now you will store your project online.

1. Visit https://github.com/
2. Create a new repository named `university-trip`.
3. Do not initialize it with a README file.
4. Copy the repository URL.

Return to your project terminal and enter:

```bash
git remote add origin REPOSITORY_URL
```

Replace `REPOSITORY_URL` with your actual repository address.

Then enter:

```bash
git branch -M main
git push -u origin main
```

Open your repository on GitHub.

**Challenge:** Can you find your `trip-plan.txt` file and see your commit history on GitHub?

## Part 6: Upload Another Change

Your friends have suggested adding one more place to visit.

1. Open `trip-plan.txt`.
2. Add the new place.
3. Save the file.
4. Add and commit the change:

   ```bash
   git add .
   git commit -m "Add another destination"
   ```

5. Upload the new commit:

   ```bash
   git push
   ```

Refresh your GitHub repository.

**Challenge:** Can you see the new change online?

## Part 7: Receive an Online Change

Now imagine that one of your friends has made a small change directly on GitHub.

1. Open your repository on GitHub.
2. Open `trip-plan.txt`.
3. Use GitHub's edit option to add a short note at the end of the file.
4. Save the change by committing it on GitHub.

Now return to your computer and enter:

```bash
git pull
```

Open your local `trip-plan.txt` file.

**Challenge:** Can you find the note that your friend added online?

## Part 8: Download a Copy of Your Project

Finally, imagine that you want to download your project onto another computer.

You can use:

```bash
git clone REPOSITORY_URL
```

Replace `REPOSITORY_URL` with your GitHub repository address.

You should now have another copy of your project, including its version history.

## Final Checklist

Before submitting your project, make sure you can do all of the following:

- Create a project folder.
- Initialize Git using `git init`.
- Check changes using `git status`.
- Add files using `git add`.
- Save different versions using `git commit`.
- Compare changes using `git diff`.
- Review saved versions using `git log`.
- Create a GitHub repository.
- Connect your local project to GitHub using `git remote add`.
- Upload changes using `git push`.
- Receive online changes using `git pull`.
- Download a project using `git clone`.

## What to Submit

Submit the following:

1. The URL of your GitHub repository.
2. Your final `trip-plan.txt` file.
3. A screenshot showing your commit history.

**Bonus challenge:** Ask a classmate to clone your repository and check whether they can access your project.