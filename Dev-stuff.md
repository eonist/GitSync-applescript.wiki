- When migrating GitSync to amnative app, impliment libgit2, this way you won't he required to instal git on the computer. 

- Fence down code in github: [fence](https://help.github.com/articles/github-flavored-markdown/#fenced-code-blocks)  

- Github markdown Todo syntax [here](https://help.github.com/articles/writing-on-github/#task-lists)  

- Execute .applescript from terminal:  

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

Now you are running the applescript from Atom, with call-backs and log etc. 
You can now debug applescript in Atom. 

**Here is the applescript language snippets in Atom:**

<img width="1109" alt="screen shot 2015-08-23 at 16 46 02" src="https://cloud.githubusercontent.com/assets/11816788/9428708/cec506b4-49b7-11e5-980a-104a0b51ad1d.png">