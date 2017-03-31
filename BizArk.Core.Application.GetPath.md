[Back to BizArk.Core.Application](BizArk.Core.Application)

Returns an absolute path relative to the ExePath. This method works with both directory and file relative paths. If the path is actually absolute, it will return the absolute path.

**Example:**
If your ExePath is `C:\Path\To\MyAwesomeTool.exe`...

	var mypath = @"..\..\My\Other\Path";
	mypath = BizArk.Core.Application.GetPath(mypath);
	Console.WriteLine(mypath);

Displays: `C:\My\Other\Path`
