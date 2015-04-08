Welcome to Dirt! 

Where Solid Foundations are Dug

# Philosophy of Dirt
1. People First
2. Best Practices Must be Easy
3. Everything should do one thing, and do it well
4. Minimal Configuration - Default settings must support the common case 

#FAQ
> ## Why is Dirt written in Ruby?
Because Ruby is a modern language, with a lot of conveniences. Because Ruby doesn't have the linguistic cruft of most other languages. Because Ruby has a leading testing community. Because Ruby developers are often nice because Matz is nice. Because, in comparison to Java and .NET, Ruby has (some) independence from large corporations. Because we already knew it, and learning a new language while building a system is difficult. 

> # Does that mean it only works for Ruby?
Not really. It runs in Ruby, but the intent is to make something language-agnostic. Git it written in C, but that doesn't mean you need to write your software in C to use it. 

> ## Will Dirt support Python/Java/etc? 
In general, the intent is yes. As long as your language has decent testing support, then Dirt should be configurable to make templates for your language. 

> ## Isn't This Just MVC Again?
MVC was originally from Smalltalk, and intended as just a Face pattern. It got coopted to be an architectural motto, and worked okay for a while. User orientated design (the Dirt Standard) is a superset of the normal CRUD view of things, except with the focus reversed. This allows for a wider view of what people can do with a system. That mental shift makes the system better for people to use. 