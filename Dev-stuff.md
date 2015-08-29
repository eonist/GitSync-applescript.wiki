- When migrating GitSync to an native app, implement libgit2, this way you won't he required to instal git on the computer. 

- Fence down code in github: [fence](https://help.github.com/articles/github-flavored-markdown/#fenced-code-blocks)  

- Github markdown Todo syntax [here](https://help.github.com/articles/writing-on-github/#task-lists)  

###Execute .applescript from terminal:  

```applescript
on run arg
	--do whatever you want with arg
	log arg's first item
	log arg's second item
end run
```
In terminal type:
```
osascript /path/to/your.applescript "testing" "abc"
```
terminal outputs: testing,abc

**In atom you can instal terminal-panel which gives you a small terminal at the bottom of atom.**

1. Hit ctrl + shift + c to copy the full path of the file you have in focus in Atom 
2. Open terminal-panel in Atom: shift+cmd+t
3. Use TextExpander to map the word "osa" to "osascript " and use enter as your trigger. Trigger this.
4. Paste the full path into the terminal-panel and hit enter.
5. Next time you want to debug you just just press up and enter to repeat the last terminal call

Now you are running the applescript from Atom, with call-backs and log etc. 
You can now debug applescript in Atom. 

Atom Applescript snippet overview [here](https://github.com/eonist/GitSync/issues/34) 

**You can now use Atom-script** Which is a package that allows you to run scripts in all the common script languages directly from atom. Hello applescript! 