[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides methods that are useful when working with files and directories.

## Static Methods
* `public static bool DeleteDirectory(string dirPath, bool deleteEmpties = false)` - Removes a directory as best as it can, this includes all files and subdirectories. Errors are ignored.
* `public static void DeleteEmptyDirectories(string dirPath)` - Removes all empty directories in the path.
* `public static void DeleteFile(string path)` - Does everything possible to delete a file, including changing the file attributes.
* `public static void EnsureDirectory(string dirPath)` - Creates the specified directory if it doesn't already exist.
* `public static string GetIDDir(int id)` - Gets a directory structure based on a number. For example, if the number passed in is 12345, 00/00/00/01/23 is passed back. Useful if you have a large number of files stored on disk.
* `public static string GetLegalFileName(string name)` - Strips illegal characters from a potential file name.
* `public static string GetUniqueFileName(string dir, string template)` - Creates a unique file name in the given directory. 
* `public static string GetUniqueFileName(string ext = "tmp")` - Creates a unique file name in the temp directory.
