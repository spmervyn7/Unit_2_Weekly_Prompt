1. List are is a mutable ordered line with items staying in the exact order as the user puts them in. Python numbers each items automatically (starting from "0" in the beginning and "-1" in the end). A list uses **square** **brackets** '\[]'. Generally, it is used when the sequence or order of items matters. Duplicate entries are allowed in a list. For example, \["Apple", "Banana"]. 

Dictionaries are an ordered sequence of labeled pairs known as **key** and **values**. The user must use the exact label to fetch the data (using a dictionary to look up data by a specific name). A dictionary uses **curly brackets** '**{}**'. Labels must be completely unique to have duplicate entries. For example, {"a": "Apple", "b": "Banana"}

2. When working with a dictionary in Python, use a key to look up a specific piece of data, just like using a word to look up a definition in a real dictionary. However, if the user tries to ask Python for a key that does not actually exist inside that dictionary, the program will crash.

When this crash happens, Python throws a specific type of error called a **KeyError**. This is Python's way of telling that it looked everywhere but it could not find the specific key the user was asking for.

3. There are two ways to avoid this crash,

Using a simple **if** statement to check if the key exists before the user tries to use it. For example, the  user can write **if "apple" in my\_dict:**. If it is there, Python reads it. If not, the program skips it safely.

Instead of using the square brackets to look up a key, the user can use an in-built function **.get()**. If the key exists, it gives you the value. If the key does not exist, instead of crashing the program, it simply returns a safe value called **None**.

