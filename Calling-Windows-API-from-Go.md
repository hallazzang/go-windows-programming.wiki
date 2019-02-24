Calling Windows API from Go is pretty simple and straightforward as
[documented in official repository](https://github.com/golang/go/wiki/WindowsDLLs).
So what I'm gonna list here are just some additional information about it.

## Should I use `syscall`, or `golang.org/x/sys/windows`?

it's recommended to use `golang.org/x/sys/windows` instead of standard `syscall` if possible:

> Yes, you should switch to x/sys. Some things crept into syscall under the covers,
> others went in because it's the job of that package to support the main repo and
> changes were required. But external packages should be using x/sys.
>
> \- Rob Pike from
> [Google Groups](https://groups.google.com/d/msg/golang-dev/cEASnHIXmLI/WUThor2mBwAJ)

You can see there are lots of Windows APIs already defined in
[`golang.org/x/sys/windows`](https://godoc.org/golang.org/x/sys/windows).
If you're gonna use only those Windows APIs listed there,
it's fine and encouraged to just use them. But if you find you need other APIs that are
not listed there, you should define it by your hands.