[Back to BizArk.Core.Application](BizArk.Core.Application)

Removes the temp directory for this application.

Uses [FileEx.RemoveDirectory()](BizArk.Core.Util.FileEx) to remove the directory returned by [GetTempPath()](BizArk.Core.Application.GetTempPath). This method will not fail if files or the directory cannot be deleted. It will simply remove everything it can and ignore the ones that it can't.