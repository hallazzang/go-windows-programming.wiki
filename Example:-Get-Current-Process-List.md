This example demonstrates how to get current process list.
Basically, you have two choices to do that:

1. Using [`WTSEnumerateProcesses`]
2. Using [`CreateToolhelp32Snapshot`], [`Process32First`] and [`Process32Next`]

Here's how to choose which one to use.

Using [`WTSEnumerateProcesses`] is bit easier, but has a limitation:
can get only limited information about process: session id, process id, process name, user sid.
If you're just gonna check if process exists by its name, it's totally fine to use this approach.
But if you want to check its parent process' id, you should use the other one and this time
you have to do more job with session id.

Personally I prefer to use `WTSEnumerateProcesses` because it's simple and in my work
I need to know which session the process belongs to.

See [examples/processlist] for details.

(WIP)

[`WTSEnumerateProcesses`]: https://docs.microsoft.com/en-us/windows/desktop/api/wtsapi32/nf-wtsapi32-wtsenumerateprocessesw
[`CreateToolhelp32Snapshot`]: https://docs.microsoft.com/en-us/windows/desktop/api/tlhelp32/nf-tlhelp32-createtoolhelp32snapshot
[`Process32First`]: https://docs.microsoft.com/en-us/windows/desktop/api/tlhelp32/nf-tlhelp32-process32first
[`Process32Next`]: https://docs.microsoft.com/en-us/windows/desktop/api/tlhelp32/nf-tlhelp32-process32next
[examples/processlist]: https://github.com/hallazzang/go-windows-programming/tree/master/examples/processlist