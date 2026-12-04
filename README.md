# praxis-report

This is a temporary repository of the source files for our praxis design report.

I am completely aware it is bad practice to commit my compiled pdf, however I do not care.

> Wow this is my only public repo thats kinda sad

## Suggest an edit

_Instructions written by Opus 5.5, if you want to avoid the trouble please just install LaTeX on your own device and clone this repo_

> [!NOTE] 
> If you have LaTeX already installed on your device these instructions are likely of no use to you. Please give me your email and I will add you as a contributor. 

The easiest way to make edits if you do not have LaTeX installed on your device is by editing it through Overleaf.

You don't need to install anything. You just need a free [GitHub](https://github.com) account and a free [Overleaf](https://www.overleaf.com) account.

Here's how it works. You make your own copy of this repo on GitHub, called a *fork*. Then you load it into Overleaf so you can edit and preview the PDF. When you're done, you copy your changes back to your fork and ask for them to be merged in, which is called a *pull request*.

### Clone the repository

You only need to do this **once**. You don't need to fork the repo again each time you make an edit (see [Making more edits later](#making-more-edits-later)).

1. **Fork the repo.** Go to https://github.com/OWNER/REPO and click **Fork** (top right), then **Create fork**. You now have your own copy at `github.com/<your-username>/REPO`. You can change it however you like without affecting the original.
2. **Download your fork.** On your fork's page, click the green **Code** button, then **Download ZIP**. Don't unzip it.
3. **Upload it to Overleaf.** Sign in at [overleaf.com](https://www.overleaf.com). Click **New Project**, then **Upload Project**, and pick the ZIP you just downloaded.
4. **Check that it compiles.** If no PDF appears, open **Menu** (top left) and set **Main document** to `main.tex`. Then click **Recompile**.

#### Using Overleaf

- The screen has three parts: the **file tree** on the left, the **source code** in the middle, and the **PDF preview** on the right.
- Click **Recompile** (or press `Ctrl`/`Cmd` + `Enter`) to update the PDF after you make changes.
- Errors show up as a red number next to Recompile. Click it to see the logs. Please fix any errors you caused before you submit.
- Double-click anywhere in the PDF to jump to the matching line of source code.
- Use the **Code Editor**, not the Visual Editor, so you don't accidentally change the formatting.
- Overleaf saves automatically. Click **History** (top bar) to see what you've changed.

### Make edits

1. **Edit the files in Overleaf.** Recompile and check that the PDF looks right and has no new errors. Write down which files you changed.
2. **Copy your changes to your fork on GitHub.** Edits made only in Overleaf never reach the repo. For each file you changed:
   1. Open the file on **your fork** on GitHub and click the pencil icon (**Edit this file**).
   2. Select everything and delete it. Then paste in the whole file from Overleaf.
   3. Click **Commit changes...**, write a short message (e.g. `Fix typo in Section 3`), and commit.
3. **New files (e.g. images):** go to the right folder on your fork and click **Add file**, then **Upload files**. To get a file out of Overleaf, use **Menu → Download → Source**, which downloads the whole project as a ZIP.

### Create a pull request

1. On your fork's main page, click **Contribute**, then **Open pull request**.
2. Open the **Files changed** tab and check that it only shows the changes you meant to make.
3. Give it a title and a short description of what you changed and why. Then click **Create pull request**.
4. I'll review it and either merge it or leave comments. To fix something, just commit more changes to your fork. They're added to the same pull request automatically, so you don't need a new one.

### Making more edits later

You **don't** need to fork or clone the repo again after each edit. Keep using the same fork and the same Overleaf project:

1. **Get the latest version.** On your fork, click **Sync fork**, then **Update branch**. This brings in everyone else's merged changes.
2. **Update Overleaf.** If someone changed files you're about to edit, update them in your Overleaf project first:
   - On GitHub, open the file and click **Download raw file**.
   - In Overleaf, click the **Upload** icon above the file tree and upload the file. Confirm that you want to overwrite it.
   - If a lot has changed, it's often faster to make a new Overleaf project from a new ZIP (steps 2–4 of [Clone the repository](#clone-the-repository)). Your fork stays the same.
3. Then repeat [Make edits](#make-edits) and [Create a pull request](#create-a-pull-request).

> [!NOTE]
> If your last pull request is still open, any new commits you make get added to it. If you want your new edits to be a separate pull request, wait until the first one is merged.

> [!TIP]
> If you have Overleaf premium (or a free trial), you can skip the copy-pasting. Make your project with **New Project → Import from GitHub** and choose your fork. After that, **Menu → GitHub** lets you push your changes to your fork and pull updates directly.
