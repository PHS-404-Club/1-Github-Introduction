# 1-Github-Introduction

Here, you'll learn the basics of code management with text editors and GitHub!

## You will need:
- The [Github desktop app](https://desktop.github.com/download/) (recommended) or Github (on your browser)
- A code text editor (You can use [VS Code](https://code.visualstudio.com/download) (preferred) or [CodeHS](https://codehs.com/) for this)

If you want a more in depth walkthrough of github, [here's a great video](https://youtu.be/a9u2yZvsqHA?si=E7EszluB11tFAC9C)!

## 1. Create your first file

1. Open VS Code (or CodeHS IDE)
2. Create a new file named `myProgram.java`
3. Copy and paste the code below into your text editor:
```java
public class MyProgram {
    public static void main(String[] args)
    {
        System.out.println("Hello World!");
    }
}
```

4. **Save the file** (Ctrl+S or Cmd+S) to a new folder on your computer (e.g., "my-first-project")

## 2. Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create an account)
2. Click the **+** icon in the top right → **New repository**
3. Name your repository (e.g., "my-first-java-project")
4. Add a description (optional)
5. Keep it **Public**
6. **Check the box** that says "Add a README file"
7. Click **Create repository**

## 3. Upload Your Code Using GitHub Desktop

1. Open **GitHub Desktop**
2. Click **File → Clone Repository**
3. Find your repository in the list and click **Clone**
4. Choose where to save it on your computer and click **Clone**
5. Open the folder where you cloned the repository
6. **Copy your `myProgram.java` file** into this folder
7. Go back to GitHub Desktop - you should see your file listed under "Changes"
8. At the bottom left, add a commit message (e.g., "Added myProgram.java")
9. Click **Commit to main**
10. Click **Push origin** at the top

## 4. Verify Your Upload

Refresh your GitHub repository page in your browser. You should see your `myProgram.java` file!

---

## Alternative: Upload Directly Through Browser

If you don't want to use GitHub Desktop:

1. Go to your repository on [github.com](https://github.com)
2. Click **Add file → Upload files**
3. Drag and drop your `myProgram.java` file (or click "choose your files")
4. Add a commit message (e.g., "Added myProgram.java")
5. Click **Commit changes**

---

## 5. Making Changes to Your Code

### Using GitHub Desktop:

1. Open your `myProgram.java` file in VS Code
2. Make a change (e.g., add another print statement):
```java
   System.out.println("I'm learning GitHub!");
```
3. **Save the file**
4. Open GitHub Desktop - you'll see your changes listed
5. Add a commit message describing what you changed
6. Click **Commit to main**
7. Click **Push origin** to upload your changes

### Using Browser:

1. Go to your repository on GitHub
2. Click on `myProgram.java`
3. Click the **pencil icon** (Edit this file) in the top right
4. Make your changes
5. Scroll down, add a commit message
6. Click **Commit changes**

---

## Quick Reference

**GitHub Desktop Workflow:**
1. Make changes to your code in VS Code
2. Save your files
3. Open GitHub Desktop
4. Review your changes
5. Write a commit message
6. Click "Commit to main"
7. Click "Push origin"

**Browser Workflow:**
1. Go to your repository
2. Click "Add file" or edit existing files
3. Make your changes
4. Add a commit message
5. Click "Commit changes"

---

## Need Help?
Message Shekinah, Aishani or the tech lead!
