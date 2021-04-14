The SampleViewer is an example how to integrate all nodes into a project.
# Usage
```java
// You need a pdf to create a SampleViewer
PDF pdf = new PDF(new File(path));
SampleViewer sv = new SampleViewer(pdf);
```
## AppearanceType
If you want to change the AppearanceType of the SampleViewer you need to call the method `sv.switchTheme(AppearanceType.DARK);`.
### DARK
__Screenshot__: tbd.
### LIGHT
__Screenshot__: tbd.
### CUSTOM
You will need to provide a path to your .css file via ``sv.setCustom_path_css(path);``