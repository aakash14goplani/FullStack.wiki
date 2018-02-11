### Topics Covered
#### [A Commit by Any Other Name](https://github.com/aakash14goplani/FullStack/wiki/History-Exploring-the-Past#a-commit-by-any-other-name)
#### [History Forensics](https://github.com/aakash14goplani/FullStack/wiki/History-Exploring-the-Past#history-forensics-1)
#### [Browsing the Log](https://github.com/aakash14goplani/FullStack/wiki/History-Exploring-the-Past#browsing-the-log-1)

<h1 align="center">A Commit by Any Other Name</h1>

* Here is our cookbook repository. I will checkout one of the existing branches. This branch here called `nogood`. I'm just looking for any old bunch of commits here. I can use `git log` to look at the history, but the problem is the default in `git log` is not very useful when you're trying to make sense of a complex history because it squashes everything in a single list, so it's hard to make sense of branches and merges and understand what really happened. So I will use git log with a few options. 

* The **graph option** gives me a nice graph-like structure where I can see how the commits and branch emerge and the decorate option shows the positional references like branches had. And finally, I will format the log so that each commit takes only one line. 
```shell
$ git log --graph --decorate --oneline
```
There, beautiful. We can see the structure of the repository now, all the references including path, branches, remote branches, the works. 
![image 1](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_1.png)

* Let's say that I want to see information about the current commit. I want to know which changes were introduced by this commit, the date of the commit, and so on. I can use the `git show` command to do that. Of course, I need to tell it which commit I want to look at. How can I refer to this commit? The obvious way is to use its hash like we did in the past or better the first few characters of the hash like this. 
```shell
$ git show 7160d61
```
![image 2](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_2.png)   
  
* However, using hashes is not always the easiest or most practical way to refer to a commit. Another way to do that is to give Git the name of a reference to this pointing at the commit. The `nogood` branch, for example, is pointing at this commit, so I can use the branch to refer to the commit. 
better the first few characters of the hash like this. 
```shell
$ git show nogood
```
![image 3](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_3.png)   

* Also, head is pointing at the branch that is pointing at the commit. This is the current commit at the moment, so I can also refer to it through head. 
better the first few characters of the hash like this. 
```shell
$ git show HEAD
```
![image 4](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_4.png)   

* What if we want to reference `a87f2cc` other commit, the second last one? There is no reference pointing at it, so it seems that our only option is to use its hash. However, there are other ways. I can start at head and add a caret (`^`). The caret means the parent commit, so now I'm asking for the parent commit of head. 
```shell
$ git show HEAD^
```

* And if I want to refer to `ecbebe` commit here, third commit, then I can use two carets. This means go to the parent of the parent of head. 
```shell
$ git show HEAD^^
```

* I can also say the exact same thing by using a tilde (`~`) sign followed by a number. You can read these as go to head and then go back to commits. This is useful, especially if you want to look at say the 10s commit before head and you don't want to tie 10 carets. You can just say `~10`. 
```shell
$ git show HEAD~2
```
![image 5](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_5.png)   

* This syntax is fine if each commit has exactly one part, but it breaks down as soon as you have commits with multiple parts like this merge commit. What if I were to refer to `007ffe9` commit, for example. It's the second parent of the second commit before head. In this case, I can direct it with this syntax. Let's see. Start from head, then go back to commits, and then pick the second part. 
```shell
$ git show HEAD~2^2
```
![image 6](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_6.png)
   
* There are other even more sophisticated ways to refer to commit. I just asked Git to show me where head was one month ago.
```shell
$ git show HEAD@{"1 month ago"}
```
![image 7](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_7.png)

<h1 align="center">History Forensics</h1>

* Let's talk about commits are connected. There are a few useful commands for that, one is `git blame`. This shows you where the lines in the file are coming from. Let's see who changed the `menu.txt` file and when. Here are all the lines in the file.   
```shell
$ git blame menu.txt
```
![image 8](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_8.png)   

* For each line, you can see the latest commit where that line was changed. 
   + The caret here means that this is the first commit that added this line to the repository, so these lines they're in the file since the first time the file was added to the project and all the other lines were changed or added in some secret commits. 
   + And here I can see the date and the old source of these changes, knew there was always my file partly change my name in my Git configuration after creating the file. 

* Another useful command is `git diff`. We already used `git diff` to compare the content of two areas like the repository and the index, but you can also use it to compare other things. For example, to commit, let's see the differences between the current commit and two commits earlier. 
```shell
$ git diff HEAD HAED~2
```
![image 9](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/2.%20Mastering%20Git/MG_5_9.png)   

* And of course, you can use branches to reference commits, so one common technique is using git diff to compare to branches. This shows all the changes between the two branches. This is very useful. Comparing branches is really useful, especially before merging stuff. 
```shell
$ git diff master spaghetti
```

<h1 align="center">Browsing the Log</h1>

Git log is the most useful command for exploring a project's history. We've already seen a few options for it, graph, decorate, and oneline, but there are many more options to git log, a huge amount of options, in fact. Git log is arguably the most complicated git command. It's super powerful. I will give you a few examples. So you are not supposed to memorize this example, so I'm just give you a quick demo of some things that git log can do. To begin with, you can get the detail diff for each commit in log like these, so you can see exactly which changes were introduced in the commit. It's also very colorful. One more option, you can filter the commits. For example, I only want to see the commits that contain the string apples in their message and there is only one of them. You can even ask for all the commits that added or removed the word apples for many file with -G uppercase. I would also use the patch option here to show which lines exactly were impacted by these changes. There, there are one, two, three commits that either added or deleted this word. And I can also see the specific changes, and in all cases, they include the string, apples. As an alternative, there is also a git grep command that is useful for this kind of history-wide text searches. Check it out if you wish. Git log can also visualize a specific range of commits. The easiest way to do this is to say, for example, git log -M, which means only show me the letters M commits in the log. You can also use two dots to express a range like this. This means shows me the commits from 5 commits before head to the parent of a head. I used to find this range syntax mildly confusing because you specify the oldest commit first here, but in the default git log output, the commits are reversed, so you see the oldest commit at bottom is that, but I did get used to it eventually. This commit arrange feature is particularly useful if you need to compare it to branches. This is a common scenario. This is not like a diff. It's a different kind of comparison. A diff can compare the files into branches, here we want to compare the histories of two branches. It's easier to understand with an example. For example, the current branch is the nogood branch. Let's say that I want to list the commits that are in the master branch, but not in the nogood branch. So you can read these as go from nogood to master and show me all the new commits that you see and here they are. If we make master right now, then these are the commits that we would get. This branch comparison is really useful. I do it all the time. Okay, I guess you've got the idea by now. Git log has a huge amount of options to show your history in a number of different ways to filter commits, to format them, and so on. Again, I definitely do not expect that you will remember these features just because I spent a few seconds introducing them, but still, I don't want to spend more time going through all these options. By the end of it, you would probably hate me. The point of this module is if you know that those features exist, then whenever you need them, they're just a quick Google search away. So let's recap. In this module, we've seen a few ways to refer to commits with special syntaxes, such as the caret and the tilde, and we've seen a few examples of commands that you can use to explore history, git diff, git blame, and git log. Here in this list, I show an example of some of the arguments we've been using. Oh, and let's not forget git show. And that was it. This module was quick, essentially warm up for the next module, which delivers the really cool stuff, how to change your history.