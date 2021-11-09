_Too many times I see monstrosities like:_

* Java developers bundling heaps of unrelated functionality into a single file

* Obsessive and excessive use of static

Etcetera. 

I’ve seen this in Minecraft’s source code, `Minecraft.Java`; thousands of lines of unrelated functionality making it an eyesore, and frankly, disgusting to look at. 

Recently I saw the BLC 3.0 `Wrapper.java` class do the same thing, containing many functions from all over the client effortlessly dumped into a single class. 

Please at least spend some time thinking about your program’s structure, so you and other developers can work with it in a trivial and extensible manner, make sure to group related functionality, to provide interfaces which actually make sense to use. 

So yeah. 

Thanks. 