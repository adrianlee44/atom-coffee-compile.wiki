Beside of global coffee-compile configurations, you can also add a `coffee-compile.cson` to the root of your project to override global coffee-compile configurations.

Before you can use this, you must enable `enableProjectConfig` in the coffee compile package.

Available options are:
- noTopLevelFunctionWrapper (true | false)
- compileOnSave (true | false)
- compileOnSaveWithoutPreview (true | false)
- focusEditorAfterCompile (true | false)
- compileCjsx (true | false)
- flatten (true | false)
- cwd (string, default '.')
- destination (string, default '.')
- source (string, default '.')

Sample config:
```coffee
cwd: 'src'
destination: 'bin'
compileOnSave: true
```