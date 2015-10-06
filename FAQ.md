**Q: Where does GitSync store passwords?** <br/>
A: GitSync does not store passwords, GitSync requests passwords from keychain

**Q: How can I trust GitSync with my password?** <br/>
A: You can always compile the .app yourself. Download the GitSync from the link provided above, open the GitSync.applescript file in Applescript edit, then inspect the code and it's dependencies. Then export the script as an .app

**Q: What about commit messages?** <br/>
A: The commit message is created based on the context of the change, and is separated into two parts the commit title is a short summary of the changes, and the description part contains more fine grained information about the change. 

**Q: Should I avoid using other Git apps when GitSync is running?** <br/>
A: Yes, its advisable to avoid git conflicts.

**Q: Can i update the repositories.xml file while the app is running?** <br/>
A: Yes, go ahead, but make sure you add correct data, or els the app will throw an error. 

**Q: Is the application heavy on the systems cpu?** <br/>
A: You should be fine with a reasonable amount of repos and reasonably sized repos. The app does not parse through each repo and each file for changes, but instead rely on GIT's own "git status" call to figure out if a change has taken place.

**Q: Can the application auto start after reboots?** <br/>
A: Yes, right click on the icon in the dock and hit start app on startup.

**Q: What if there are conflicts while GitSync tries to sync?** <br/>
A: GitSync takes a non-destructive approach when conflicts occur. If GitSync stumbles upon a conflict GitSync will try again in the next interval until the user shuts GitSync down and resolves the issue via terminal, or the Github app etc. then open GitSync again and it will continue operations as usual.

**Q: What was the motivation behind building GitSync?** <br/>
A: I use [Textastic](http://www.textasticapp.com) a lot on my iPhone and iPad. Textastic can edit code you have stored on an ftp server, but it doesn't support GitHub. So the process of synchronising to GitHub gets in the way of having fun coding. So voila GitSync saw the light of day. 

**Q: How do i get GitSync to work with iCloud?**  
A: Find the path to your ICloud Textastic folder, drag n drop the folder to terminal is a good way to do this. The textastic folder is under ~/Library/Mobile Documents/Textastic/ Then when you have the path, use this path in the repo.xml file. The current beta doesnt allow spaces in the path so escape the space with a backslash \

**Q: What happens if there are changes to a doc on the mac that has not propegated to the ipad, and then you edit the ipad version?**
A: IOS it self will show a window where you are asked which version to use. 