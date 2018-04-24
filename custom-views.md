# Custom View

## Need for custom views, when we want some own look and feel on view apart from android default views, like drawing chart, circles or any shapes
## Extended by view class to get all view properties

Some properties to look for
-  their overloaded constructors
-  onMeasure
-  getWidth
-  getHeight
-  getPaddingLeft
-  getPaddingRight
-  getPaddingTop
-  getPaddingBottom
-  onDraw
-  invalidate
-  postInvalidate
-  custom attributes used while defining view in xml file

## Paint
## Canvas
(https://developer.android.com/training/custom-views/custom-drawing.html)

Some canvas methods
- drawCircle
- drawArc
- drawBitmap
- drawLine
- drawLines
- drawOval
- drawPath
- drawRect
- drawText

## Use java interfaces to communicate from view to any class (Activity or Fragment)