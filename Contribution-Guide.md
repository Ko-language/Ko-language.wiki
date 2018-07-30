## How to add issues 

  _If it is difficult, please refer to registered issues_ :smiley:


* **The title of the issue should be as follows.**

      [Filename to be revised] : [Summary of Issues]

      e.g ) Hello.g4 : Add unary operator

 
* **The content must include why the code has to be modified and etc.**


* **After completing the issue, please assign a right label to the issue.**  
   (Bug, Enhancement, Question, etc.)


*** 


## How to create commit

_The commit guide refers to the following :_
     _https://item4.github.io/2016-11-01/How-to-Write-a-Git-Commit-Message/_
* **When creating a commit, please separate the title and content.**
 
    To separate title and content, you can use command like this!

    `git commit -m "[Filename to be revised] : Summary of code revision" -m " Description of code revision"`
  
    First commit message is _title_ of commit and the second one is the _content_.

  The content of commit must include **why the code is modified**, **the description of code you modified** and etc.


* **Use issue tracker at the end of the commit**

    - Use `Closes #issue_number` for enhancement
    - Use `Fixes #issue_number` for bug

    Here is example of commit : https://github.com/gayeon1025/Ko-language/pull/10  