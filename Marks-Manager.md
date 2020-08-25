Everything goes around the class `top.nololiyt.yueyinqiu.bukkitplugins.marksapi.MarksManager`.  
It's a singleton class, and you can invoke its static method `getInstance()` to get the instance.

Then you can invoke `getMark(String, MarkRelatedValues)` to easily get a location by a key with provider prefix, and you can get all the keys by `getAllMarksKey(MarkRelatedValues)`.
Although I don't know how you can get the key and the prefix separately, but the method `getMark(String, String, MarkRelatedValues)` is provided, and you can separately pass the key and the prefix.

If you can provide marks, you should get invoke `marksProviders()` to get the list of providers.  
It's a custom class instead of `List<E>`, and all the operations are thread-safe.
Then you can invoke `add(MarksProvider)` to add your provider. And if your provider is disabled, please invoke `remove(MarksProvider)` to remove it.