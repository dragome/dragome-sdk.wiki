Using this method in configuration, ex: by priority

``` java
public void sortClassPath(ClassPath classPath)
{
	classPath.sortByPriority(new PrioritySolver()
	{
		public int getPriorityOf(String string)
		{
			if (string.contains("/classes"))
				return 2;
			else if (string.contains("dragome-"))
				return 1;
			else
				return 0;
		}
	});
}
```