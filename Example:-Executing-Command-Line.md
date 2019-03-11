You probably know how to execute external commands in Go.
Correct, it's [`os/exec`][] that does the job.
Here's a simple example using it:

```go
package main

import "os/exec"

func main() {
	if err := exec.Command("notepad", "foo.txt"); err != nil {
		panic(err)
	}
}
```

This code runs *notepad.exe* with argument `"foo.txt"`.
You can see a Notepad window pops up and ask you whether to create a new file with name *foo.txt* or not.

Okay then, is it possible to pass a string argument for filename that contains spaces?
Try it yourself:

```go
if err := exec.Command("notepad", "foo bar baz.txt"); err != nil {
	panic(err)
}
```

It works well. Actually, [`os/exec`][] automatically quotes arguments under the hood.
So most of the time, simply passing string arguments to `exec.Command*` function is enough.
But if you look carefully the [documentation for `exec.Command`], you can find this note:

> On Windows, processes receive the whole command line as a single string and do their own parsing.
> Command combines and quotes Args into a command line string with an algorithm
> compatible with applications using CommandLineToArgvW (which is the most common way).
> Notable exceptions are msiexec.exe and cmd.exe (and thus, all batch files),
> which have a different unquoting algorithm. In these or other similar cases,
> you can do the quoting yourself and provide the full command line in SysProcAttr.CmdLine,
> leaving Args empty.

It says that you need to quote the full command line yourself at some time.
Keeping that in mind, let's think about this situation.
You have a full command line from arbitrary source.
You wish to run this full command line as-is.
How can you do that with [`os/exec`]?

[`os/exec`]: https://golang.org/pkg/os/exec/
[documentation for `exec.Command`]: https://golang.org/pkg/os/exec/#Command?GOOS=windows