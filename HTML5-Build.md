**NOTE**: At the moment HTML5 build only works with full source Unreal Engine until this [pull request](https://github.com/EpicGames/UnrealEngine/pull/3177) been merged into a released version of the Unreal Engine. You have to replace the following lines to **Engine/Source/Programs/UnrealBuildTool/HTML5/HTML5ToolChain.cs**:

``` c#
if (Item.ToString().Contains(".js"))
    ReponseLines.Add(string.Format(" --js-library \"{0}\"", Item.AbsolutePath));
``` 

with this:

``` c#
if (Item.ToString().Contains(".jspre"))
    ReponseLines.Add(string.Format(" --pre-js- \"{0}\"", Item.AbsolutePath));
else if (Item.ToString().Contains(".js"))
    ReponseLines.Add(string.Format(" --js-library \"{0}\"", Item.AbsolutePath));
```

<br><br>
[**NEXT &nbsp;→**](About Events)