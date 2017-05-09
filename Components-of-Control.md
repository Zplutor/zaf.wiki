## Components
In zaf, a control is a rectangle area which is described by a `zaf::Rect` object. The two fields of `zaf::Rect`, `position` and `size` describe the position and the size of the area respectively.  `GetRect` and `SetRect` methods of `zaf::Control` can be used to access the rectangle.

The rectangle area of a control is divided into three parts, they are border, padding and content, as the picture shows:

![](Components-of-Control_0.png)

Border is described by a `zaf::Frame` object, which has four fields named `left`, `top`, `right` and `bottom`, they describe border thickness of each direction. `GetBorder` and `SetBorder` methods can be used to access border thickness, and `GetBorderColor` and `SetBorderColor` can be used to access border color.

Padding is described by a `zaf::Frame` object as well. `GetPadding` and `SetPadding` methods can be used to access padding thickness. Padding has no color, so it displays background color of the control.

Besides border and padding, the rest area in control is content. `GetContentRect` method can be used to get the rectangle of content, and `GetContentSize` can be used to get the size of content. Content has no color as well, it displays background color of the control.

## Coordinate Systems
There are two coordinate systems in a control. One is control coordinate system, which origin is located at upper-left point of control area. Other one is content coordinate system, which origin is located at upper-left point of content area. As the picture shows:

![](Components-of-Control_1.png)

The return value of `GetContentRect` uses control coordinate system. If a control has 1 unit border thickness and 1 unit padding thickness, then `GetContentRect` would return a rectangle which position is (2,2).

Child controls use content coordinate system of parent, and their drawing areas are restricted in content area of parent. It means that child controls can only display within content, and can never beyond the area. For example, adding a child control with position (0,0) to a control with 2 units border thickness and 4 units padding thickness, the child control is located at the upper-left corner of content, rather than the upper-left corner of control, as the picture shows:

![](Components-of-Control_2.png)

Note that when drawing in the `Paint` method of control, the coordinate system used by canvas is control coordinate system rather than content coordinate system. It means that a self-drawing control can draw something in border and padding area, not only in content area, although it is unnecessary in most cases. To draw in content area properly, `GetContentRect` is required to get the rectangle of content.