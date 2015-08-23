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