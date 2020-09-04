Everything goes around the class `top.nololiyt.yueyinqiu.bukkitplugins.marksapi.MarksManager`, a singleton class, whose static method `getInstance()` will return the instance.

Then you can invoke the method `getMark(String, MarkRelatedValues)` to get a location by a key with its provider prefix, and `getAllMarksKey(MarkRelatedValues)` to get all keys with prefix.  
Although we don't know how to get the key and the prefix separately, but the method `getMark(String, String, MarkRelatedValues)` is provided, so you can separately pass the key and the prefix.

If you can provide marks, please implement a `top.nololiyt.yueyinqiu.bukkitplugins.marksapi.MarksProvider`, and invoke `marksProviders()` to get a list of providers.  
This list is an instance of a custom class, to which all the operations are thread-safe.  
Then you can invoke `add(MarksProvider)` to add your provider. And if your provider is disabled, please invoke `remove(MarksProvider)` to remove it.