[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Extensions for classes within the Drawing namespace.

## Static Methods
* [`public static Size ResizeMin(this Size sz, Size min)`](BizArk.Core.Extensions.DrawingExt.ResizeMin) - Proportionally resizes a Size structure so that it is no smaller than the min size.
* [`public static Size ResizeMin(this Size sz, int width, int height)`](BizArk.Core.Extensions.DrawingExt.ResizeMin) - Proportionally resizes a Size structure so that it is no smaller than the min size.
* [`public static Size ResizeMax(this Size sz, Size max)`](BizArk.Core.Extensions.DrawingExt.ResizeMax) - Proportionally resizes a Size structure so that it is no larger than the max size.
* [`public static Size ResizeMax(this Size sz, int width, int height)`](BizArk.Core.Extensions.DrawingExt.ResizeMax) - Proportionally resizes a Size structure so that it is no larger than the max size.
* [`public static Size ResizeOverflow(this Size sz, Size max)`](BizArk.Core.Extensions.DrawingExt.ResizeOverflow) - Proportionally resizes a Size structure so that at least one side is no larger than the max size.
* [`public static Size ResizeOverflow(this Size sz, int width, int height)`](BizArk.Core.Extensions.DrawingExt.ResizeOverflow) - Proportionally resizes a Size structure so that at least one side is no larger than the max size.
* [`public static Rectangle Position(this Rectangle rect, Rectangle parent, PositionStyle style)`](BizArk.Core.Extensions.DrawingExt.Position) - Changes the coordinates for the rectangle.
* [`public static Point Position(this Size sz, Rectangle parent, PositionStyle style)`](BizArk.Core.Extensions.DrawingExt.Position) - Gets the location to place an object of the given size within a parent area.
* [`public static void SetTop(this Rectangle rect, int top)`](BizArk.Core.Extensions.DrawingExt.SetTop) - Sets the Top property.
* [`public static void SetLeft(this Rectangle rect, int left)`](BizArk.Core.Extensions.DrawingExt.SetLeft) - Sets the Left property.
* [`public static void SetRight(this Rectangle rect, int right)`](BizArk.Core.Extensions.DrawingExt.SetRight) - Sets the Right property.
* [`public static void SetBottom(this Rectangle rect, int bottom)`](BizArk.Core.Extensions.DrawingExt.SetBottom) - Sets the bottom property.
* [`public static string ToMemSize(this long numBytes)`](BizArk.Core.Extensions.DrawingExt.ToMemSize) - Gets a string that represents the number of bytes.
* [`public static MemSize SizeOf(this Image img)`](BizArk.Core.Extensions.DrawingExt.SizeOf) - Gets the number of bytes for an image.
