This page provides the release notes for production versions of BizArk3.

## Version 4.0.0 (12/7/2018)
* Major breaking changes to BizArk.Data (NOTE, used to be BizArk.Data.SqlServer). This represents the first version of this project that I believe is production ready. Individual changes are not listed, but check out the [Getting Started](Getting-Started-With-BizArk-Data) guide to learn how to use this project.
* Breaking changes to BizArk.Core. Using IEnumerable instead of arrays in many places. This is just to be more in-line with modern practices in .Net and to avoid unnecessary conversions.
* BizArk.Core.Extensions.ImageExt.ImageExt - Added Save method.
* BizArk.Core.Extensions.StringExt.StringExt - Improved Wrap() method to better support various newline combinations.
* BizArk.Core.Extensions.EnumerableExt.EnumerableExt - New class to provide some useful extension methods to IEnumerable.
* BizArk.Core.Util.FontManager - Brought back the ability to manage fonts. Custom fonts are not supported in Linux using this class.

## Earlier releases
Release notes are available for earlier releases in NuGet.