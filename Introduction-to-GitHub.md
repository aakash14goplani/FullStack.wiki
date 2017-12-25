### Topics Covered

#### [Introduction](https://github.com/aakash14goplani/FullStack/wiki/Introduction-to-GitHub#introduction-1)
#### [Types of Git Commands](https://github.com/aakash14goplani/FullStack/wiki/Introduction-to-GitHub#types-of-git-commands-1)
#### [SHA1](https://github.com/aakash14goplani/FullStack/wiki/Introduction-to-GitHub#sha1-1)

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