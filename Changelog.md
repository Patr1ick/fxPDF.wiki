### v1.1:
- __Added__ Possibility to change the quality of the rendered image via dpi (MinimalViewer)
- __Added__ ImageTools
- __Updated__ PDFBox version to 2.0.24
- __Changed__ Zoom: The viewer scales now the image and do not render it again if the scaleFactor has changed which is slower than just scale the image
- __Changed__ Renamed several methods
- __Changed__ Project structure
- __Changed__ SplitPane Divider Color

## v1.0:
- __Added__ MinimalViewer
- __Added__ SampleViewer
- __Added__ PDFContent
- __Added__ ZoomTool
- __Added__ Parameter for the ViewerEvent
- __Added__ Launcher for the jar executable
- __Added__ Drag'n'Drop to open new PDF
- __Renamed__ CustomEvent, etc. to ViewerEvent, ViewerActionEvent and ViewerEventHandler
- __Changed__ Dark Theme
- __Changed__ ViewerActionEvent for better synchronization between the nodes 
- __Removed__ Viewer (replaced by MinimalViewer)
- __Removed__ PDFViewer (Replaced by SampleViewer)
- __Removed__ PagePreview due performance issues
- __Updated__ to Java 11
- __Updated__ project to JavaFX 11
- __Updated__ project to Maven project