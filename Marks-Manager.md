Everything goes around the class `top.nololiyt.yueyinqiu.bukkitplugins.marksapi.MarksManager`, a singleton class, and you can invoke its static method `getInstance()` to get the instance.

Then you can invoke its method `getMark(String, MarkRelatedValues)` to get a location by a key with provider prefix, and `getAllMarksKey(MarkRelatedValues)` to get all keys with prefix.  
Although I don't know how you can get the key and the prefix separately, but the method `getMark(String, String, MarkRelatedValues)` is provided, so you can separately pass the key and the prefix.

If you can provide marks, you should invoke `marksProviders()` to get a list of providers, an instance of a custom class, to which all the operations are thread-safe.  
Then you can invoke `add(MarksProvider)` to add your provider. And if your provider is disabled, please invoke `remove(MarksProvider)` to remove it.