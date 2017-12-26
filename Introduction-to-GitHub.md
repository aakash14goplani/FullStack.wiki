### Topics Covered

#### [Introduction](https://github.com/aakash14goplani/FullStack/wiki/Introduction-to-GitHub#introduction-1)
#### [Types of Git Commands](https://github.com/aakash14goplani/FullStack/wiki/Introduction-to-GitHub#types-of-git-commands-1)
#### [SHA1](https://github.com/aakash14goplani/FullStack/wiki/Introduction-to-GitHub#sha1-1)
#### [Storing Things]()

### Introduction

* Imagine that Git is layered like an onion. We won't to try and understand the whole onion at once. That would be very ambitious to eat the whole onion. Instead, we will peel off the layers of the onion until we reach Git's conceptual core.

* If you look up Git on Wikipedia, you will read that **it's a distributed revision control system**. That's a mouthful. Not only Git does what other revision control systems do, it does that in a distributed way that's harder to understand than, for example, subversion that is client server.

* That's a lot of stuff to wrap your head around, so let's make it easier by peeling off one layer. Let's remove distribution. In this first part of your training, _imagine Git is not distributed at all. If you can imagine that there is only one computer in the world, then there is a repository in that computer_. That's all you want to think about for the moment. _So Git becomes just a revision control system, no distribution_. However, a revision control system is still a complex beast. It includes things such as history branches, merges. And these features make things more complicated, so let's make it simple instead again.

* Let's peel off one more layer. What happens if you _forget about branches, history,_ and the like? Now we have a smaller onion. _You can call it a content tracker because that's all it does_. It tracks content files or directories. And if you look at Git's documentation, you will see that this is actually Git's definition of itself, Git, the stupid content tracker. If you look at it as a content tracker, then Git is easier to understand, but let's take this one step further. 

* _Forget even about tracking files_. Forget about the notion of a commit or versioning. Let's look at the very core of the onion, _the basic idea behind it, and I would say that at its core Git is just a map, a simple structure that maps keys to values. And this structure is persistent. It's stored on your disk_.

### Types of Git Commands

1. **Plumbing Command**: The low-level commands, are called _plumbing commands_ such as `cat-file`, `hash-object`, and a few more. These are the basic building bricks that the porcelain commands are built upon. You might never need to use the plumbing commands unless you're doing some advanced Git scripting or the like. 

2. **Porcelain Command**: The more (high-level)user-friendly commands are called _porcelain commands_. e.g. `add`, `commit`, `pull`, `push` etc.


**Note**: 
   * Now understanding all these commands can be hard, some of them can be confusing; however, here is a key point. 
   * You could argue that the secret to Git is not about knowing the commands, either porcelain or plumbing. 
   * Instead, the secret to Git is about **knowing the conceptual model behind the Git**. 
   * If you want to use Git safely and unleash all of its power and not get in trouble, then don't look at the commands. Look at the model instead. Once you do, the complexity of the Git commands kind of fades away. Suddenly Git looks simple, even elegant. You don't get stuck anymore. 
   * So if you really want to become a Git master, then you should understand the model, and then you will also understand the commands much more deeply after you understand the model.

### SHA1

* Git, at its core, is just a map. That means that it's a table with keys and values. 

* The values are just sequences of bytes, for example the content of a text file or even a binary file. Any sequence of bytes can be a value. 

* You can give a value to Git, and it will calculate a key for you, a hash. Git calculates hashes with a SHA1 algorithm.

* Every piece of content has its own SHA1. For example, let's take a piece of content, the string `Aakash Goplani`. If you ask Git to generate a SHA1 out of this string, then you will get this hash, exactly this one. There is only one hash for this string. SHA1s are 20 bytes in hexadecimal format, so they are a sequence of 40 hex digits. These will be Git's key to store this content in the map. 

* We can also calculate the SHA1 on command line using a low-level plumbing command: `git hash-object`, 
```shell
C:\Users\AakashGoplani>echo "Aakash Goplani" | git hash-object --stdin
4b35045ce6e4713079261b2c1ead538091d37a86
```

* And here is the result. This is the SHA1 for the string `Aakash Goplani`. If you change anything in the content, a single letter, for example, 
```shell
C:\Users\AakashGoplani>echo "aakash goplani" | git hash-object --stdin
319d1f20eb31670585f1dba0fdc39c27698d4856
```
then you get a completely different SHA1. Every object in Git repository has a SHA1. 

* If you put the string `Aakash Goplani` in the file and store this filing Git, then the SHA1 we just generated will identify the file. Directories also have their own SHA1, as do comments and so on.


### Storing Things

* So we have seen that Git is a map where the keys are SHA1s and the values are pieces of content, but I also said that Git is not just a map, it's a persistent map (ie it preserves the previous version of itself when it is modified). 

* Where does persistence come from? Let's go back to the Git hash-object command we used a few minutes ago. If I want the `Aakash Goplani` content to be persistent, I can add the `-w` argument to this command. `-w` stands for write.
```shell
$ echo "Aakash Goplani" | git hash-object --stdin -w
e094bd04bb2caf22011ca0d3036ff93ba93edddd
``` 

* Apparently nothing changed, but if you look at the hidden files and directories, on this computer I do that the `ls -a` switch, then we can see a new hidden subdirectory called `.git`. This is where your Git repository goes. So, now Git has a place to save stuff. Let's peek inside the `.git` directory. 

* There are a few files and folders here, but for now just look at this directory here, **objects**. This is called the **object database**. It's the place where Git saves all its objects like the string `Aakash Goplani` we just saved. Let's peek inside. Ignore this too, the `info` and `pack` subdirectories. For now they're not important. Instead, look at this subdirectory here. Its name is `e0`, and these are the first two hexadecimal digits of the SHA1 of the content we just saved. And if we look inside `e0`, there is a file in here, and the name of the this file is the remaining digits of the SHA1. It uses this scheme to organize content and spread it over multiple directories. It's just a trick to avoid piling up all the content into a single huge clutter directory. Our original string, `Aakash Goplani`, is inside this file. This is what Git calls a _blob of data_. A blob is a generic piece of content.

* However, the original string has been mangled a bit inside the file. Git added a small letter and compressed the content to save space. So we can't just open the file and read it, but we can use another low-level plumbing command to look at the content. It's called `git cat-file`. `git cat-file` takes the SHA1 of an object and an argument. If we run it with the `-t` argument, it stands for type, `-s` stands for size, Git asks us what this piece of content is. It's a blob. 
```shell
$ git cat-file e094bd04bb2caf22011ca0d3036ff93ba93edddd -t
blob

$ git cat-file e094bd04bb2caf22011ca0d3036ff93ba93edddd -s
15
``` 
And if we run it again with `-p` for pretty printing, then Git unzips the object, removes the other, and it prints out the actual content of the blob. 
```shell
$ git cat-file e094bd04bb2caf22011ca0d3036ff93ba93edddd -p
Aakash Goplani
```
And here it is, the string `Aakash Goplani` there. So far we have seen that Git is able to take any piece of content, generate a key for it, a SHA1, and then persist the content into the repository as a blob, a persistent map. This is the very basic of the Git model. Let's build on this and move on to the next layer of the onion.