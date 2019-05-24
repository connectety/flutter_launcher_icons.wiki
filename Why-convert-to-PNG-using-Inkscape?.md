# Why convert to PNG using Inkscape?
A library such as flutter_svg can only be run using the flutter command (might be wrong). The flutter command does not allow to execute non-flutter dart code, such as flutter_launcher_icons (might be wrong).

The following explains why the last option of [the considered options](https://github.com/fluttercommunity/flutter_launcher_icons/issues/20#issuecomment-476254508) was implemented.

### A fork of flutter_svg, which does not have any dependencies on flutter 
Rewriting and maintaining a fork of flutter_svg would likely be too much effort and is out of scope.
(But if you want to create such a fork, help is welcome.)

### Creating a standalone library just for this
Creating and maintaining a whole SVG-library would take too long / too much effort and is out of scope.
(But if you want to create or know such a library, help/notice is welcome.)

### Using flutter_svg via a workaround
To run flutter_svg library one would create a fake-app which would include a test. When 'flutter test' would be run, the test would generate the SVG. This then again would be run via console from flutter_launcher_icons.
This approach has several issues and among them, the resolving dependency for the fake-app, through the plugin. Also, while reading through flutter_svg I got the feeling (not based on facts), that some SVG things might not be implemented or working correctly.
This was not done due to the very hacky code this would require.

### Running some non-dart code via console
This was chosen due to being the only option left.

## Why Inkscape?
Inkscape is open-source, feels quite finished and has a useful CLI. Apart from that, a big portion of the users who will use the SVG-feature likely already have it installed.
It may be possible to use other programs via the custom install path option.
