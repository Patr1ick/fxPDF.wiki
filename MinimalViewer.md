# Usage
## Declaration
```java
// You need a PDF for the MinimalViewer
PDF pdf = new PDF(new File(path));
// With constructor
MinimalViewer mv = new MinimalViewer(pdf);
// With MinimalViewerBuilder
MinimalViewer mv = new MinimalViewer.MinimalViewerBuilder().
    .setPDF(pdf)
    .setAppearanceType(AppearanceType.Dark)
    .setCustomPath(path)
    .build();
```
## Appearance Type
There are three types:
### DARK
The dark mode will change the color of the background and the scrollbar with a darker color.   
__Screenshot__:
tbd.
### LIGHT
The dark mode will change the color of the background and the scrollbar with a lighter color.  
__Screenshot__:
tbd.
### CUSTOM
If you set the Appearance Type to CUSTOM, you will provide a path to your .css file. Note that this is currently not tested!