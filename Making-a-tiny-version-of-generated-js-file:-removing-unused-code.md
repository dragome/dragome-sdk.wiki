For activating unused code deletion, add the following method in configuration class:
``` java
public boolean isRemoveUnusedCode()
{
	return true;
}
```

Also you can config additional code keep settings by this method:

``` java
public URL getAdditionalCodeKeepConfigFile()
{
	return DragomeConfiguration.class.getResource("/additional-code-keep.conf");
}
```

_/additional-code-keep.conf_ format is the same of Proguard config files:

``` java
-keep class com.badlogic.gdx.assets.loaders.AsynchronousAssetLoader { *; }
-keep class com.badlogic.gdx.tests.dragome.GearsLauncher { *; }
-keep class com.badlogic.gdx.backends.dragome.DragomeApplication { *; }
-keep class com.badlogic.gdx.Gdx { *; }
-keep class com.badlogic.gdx.* { *; }
-keep class com.badlogic.gdx.utils.Disposable { *; }
-keep class com.badlogic.gdx.graphics.glutils.VertexData { *; }
```




