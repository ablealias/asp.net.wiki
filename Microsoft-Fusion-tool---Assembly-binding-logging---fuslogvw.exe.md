**Microsoft Fusion Tool** helps to find the Type Load Exceptions and Assembly binding, Assembly Version, and Culture mismatch issues. _**fuslogvw.exe**_ tool will help you diagnose why the .NET framework can't locate the assembly at run time. The common language runtime's failure to locate an assembly typically shows up as a _**TypeLoadException**_ in your application. 

To enable the _Fusion Logs (Assembly binding logging) in Registry_ 
1. 	Open Registry Editor
1. 	Go to `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Fusion`
1. 	Change the value of EnableLog to 1. If this key doesn’t exist, create it (DWORD(32-bit) type)
	
To find an assembly's token use the VS Command prompt and type **`> sn -T dllname`**