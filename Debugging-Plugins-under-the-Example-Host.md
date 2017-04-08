## To debug a Photoshop filter under the example host in Visual C++:

1. Set the target path in the **Debugging** property page to the path of the example host executable, (e.g. _C:\ExampleHost\HostTest.exe_).
2. Set the Debugger Type to **Mixed**,  this will allow the debugger to attach to the managed host process and debug the native plugin code.
3. Copy (or place a shortcut to) the filter into the Example Host's Plug-Ins folder,
4. Start the debugger and execute your plugin.

See [http://msdn.microsoft.com/en-us/library/kbaht4dh.aspx](http://msdn.microsoft.com/en-us/library/kbaht4dh.aspx) for more information about mixed mode debugging.