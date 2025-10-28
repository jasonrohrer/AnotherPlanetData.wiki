So, you've been elected content leader. Now what?

---

Here's a general outline of how to add official content to AHAP.
- GitHub access
  - You should get an email from Github inviting you to collaborate on this repository. Follow the prompts to accept this invitation.
- download an .oxz and place in import folder
- in the Editor
  - add transitions for the new objects
  - create a Scene (map) for play testing, save and export it
- start up a test map server
- play test your new world
- git
  - on Windows, install [Git For Windows](https://gitforwindows.org/)
  - git config (understand your privacy)
    - https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup
  - git commands
- release a new AHAP version
  - a little copy/paste with the Update Gate site and your local client to authorize a version update
  - Jason's script does some magic and releases a new version
  - don't forget to pull Jason's automated commit, to complete the cycle

Notes for Windows users (not sure where to put this yet):
> There are two BAT scripts that ship with the Windows version, and I think they are in the Steam version too (but he will have to navigate to the installed files to find them).
>
> To get setup, he should run:
contentLeaderSetup.bat
>
> Then, after he's done editing, he can run:
copyChangesToRepo.bat
>
> These scripts are agnostic in terms of the git setup, and they don't call git directly.  They assume you are using some external tool of your choice to commit and push (like Github Desktop).