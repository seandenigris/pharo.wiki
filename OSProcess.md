Interesting ML Threads:
- [Sending SIGINT (or Not)](http://forum.world.st/Canceling-a-PipeableOSProcess-tp3991640.html)
- [Command Shell is much cooler than I know](http://forum.world.st/PipeableOSProcess-shell-interaction-tp4692906.html)
- [Blocking Output Trap](http://forum.world.st/Does-PipeableOSProcess-require-some-finalization-clean-up-tt4630507.html#a4630753)
- [ENV Variables](http://forum.world.st/OSProcess-PATH-tp3603346.html)

## PIDs
Sometimes you need to know the pid of a long-running process. Let's say we want to run Jenkins. The problem with the standard idiom:
```smalltalk
aString := '/usr/bin/java -jar "/path/to/jenkins.war'.
p := PipeableOSProcess command: aString.
```
is that `p` is a *shell* process that launched `java`, not the `java` process itself.

### Solutions

## `ProxyPipeline` (via David T. Lewis)
This looks like the first choice for most situations 
> CommandShell itself uses a ProxyPipeline to represent one or more process proxies from a command line, so you can use that class directly to evaluate a command line: 
```smalltalk
ProxyPipeline command: '/bin/sleep 10'
```

## Total Control
For example, if you need/want to do your own argument parsing, see [PipeableOSProcess - The Long Way](#pipeableosprocess---the-long-way)

### Other (Worse) Solutions

#### Ugly Workaround using Shell Magic
```smalltalk
  p := PipeableOSProcess command: '/usr/bin/java -jar "/path/to/jenkins.war" & { echo $! ; }'. 
  p output lines first.
```

#### Using `exec` (via Norbert Hartl)
> You should be able to exec your command. An `exec /usr/bin/java -jar "/path/to/jenkins.war"` (if it works) will replace the shell with the execution of the java process.

The downside, per David T. Lewis, is:
> it may a bit confusing because the process proxy will think that it is running a shell even though that shell has done an exec to replace itself with the /usr/bin/java executable.

#### Using CommandShell (via David T. Lewis)
> One way to avoid this confusion is to do the unix shell processing in 
Smalltalk rather than relying on an external unix shell. That is what 
CommandShell does, so you could run the /bin/sleep program like this and 
let CommandShell do all the work that would otherwise be done by /bin/sh. 
>        `CommandShell command: '/bin/sleep 10'`
> _But this is still not quite right, because CommandShell will also open a user 
interface window, and that is not what you want._

#### UnixProcess (via Yanni Chiu)
```smalltalk
process := UnixProcess 
	forkJob: job 
	arguments: args 
	environment: env 
	descriptors: nil. 
	^ process pid 
```
> Note that no "sh" is run, so you may need to set some environment 
variables yourself.

## PipeableOSProcess - The Long Way
This gives you total control (at the obvious cost of LOC!). Reasons you may want to use this:

- If you need/want to do your own argument parsing (e.g. a path with "can't" in it can get complicated to escape for both Smalltalk and the shell (i.e., `can\''t`)
- If you need/want the pid of a (esp. long-running) child process. See [PIDs](#pids)

```smalltalk
	env := CommandShell new environment.
	pwd := '/'.
	args := Array
		with: '-DJENKINS_HOME=/path with spaces/.jenkins'
		with: '-jar'
		with: '/path/with/another space/jenkins.war'
		with: '--httpPort=####'
		with: '--ajp13Port=####'.
	desc := Array with: nil with: nil with: nil.
	p := PipeableOSProcess
		new: '/usr/bin/java'
		arguments: args
		environment: env
		descriptors: desc
		workingDir: pwd
		errorPipelineStream: nil
```

1. http://forum.world.st/Running-in-background-with-OSProcess-tp4615534.html