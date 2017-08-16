### A few words about what's going on.

**The purpose.**
I currently learn C# as my first serious programming skill. During my past  there were cases where I found myself stuck with certain exercises having no idea of how to solve them and I spent hours with google trying to find similar tasks and their solutions. I thought that it would be helpful to have single place with solutions and their explanations for every exercise in my textbook. When I start to learn C#, that experience led me to an idea to create such a place for people who have troubles during learning the same as I had. And even if that wouldn’t help anyone, it is still a good idea to track your own learning progress.
 
**The textbook.**
I've chosen the "Visual C# How To Program" by Paul and Harvey Deitel because I was very satisfied with their previous book "C++ How to Program", which in turn my friend advised me to start learning programming with. The textbook subjectively has two major disadvantage: it is very expansive and it has no eBook version, which prevent it to be read on the go (the paper version is very heavy). But for all the rest – it is a masterpiece. I assume that you have the textbook and together with rights matter that is the reason I don't include any text from the book in any of my code files. The textbook can be bought or rent here:  
https://www.amazon.com/Visual-How-Program-6th-Deitel/dp/0134601548  
And code examples can be downloaded here:  
http://deitel.com/bookresources/vcsharphtp6/examples.zip

**Coding style (braces position).**
In my opinion the main coding style purpose is to help our brain to recognize a code structure as soon as it possible. And despite it is possible to read any code fast enough after some practice, I do personally believe that Allman coding style with it’s clear and precise blocks and indentations is the best thing ever invented yet. I do not understand the "waste of space" arguments because we mostly have no any space limits and the clear view is subjectively more important than space saving. Fortunately, my opinion matches the C# Coding Conventions, which I am trying to follow.  
https://msdn.microsoft.com/en-us/library/ff926074.aspx

**Indentations (spaces vs. tabs).**
Just watch this before you continue:  
https://www.youtube.com/watch?v=SsoOG6ZeyUI  
If to look at this major debatable question seriously, tabs have their own advantages over spaces, as it mentioned in countless topics in the web, like in this one, written by Lea Verou:  
http://lea.verou.me/2012/01/why-tabs-are-clearly-superior/  
But most of modern coding styles, including styles of C#, Mozilla, Google's C++ and Java, JavaScript and Qt are insist on using spaces. The number of spaces to use as a single indentation level is another holy war field. My opinion is that there should be as minimum spaces for a level as possible but still enough to fast and easy distinguish one level from another. I did say 2 is good enough until I met some text editors, where 2 was visually very close to 1, so for my personal projects where no standards apply (like personal C++ projects) I do use 3 spaces for a level. But again, C# has its Coding Conventions, which clearly states that 4 spaces should be used for a level. Almost every modern IDE has a possibility to replace a tab with desired number of spaces, so using spaces instead of tabs shouldn't be very inconvenient.

**End of line characters (LF, CR and CRLF).**
The concepts of EOL characters are well explained in the Wikipedia:  
https://en.wikipedia.org/wiki/Newline  
Despite C# coding conventions don’t mention a specific newline character to use and despite GitHub recommends the using of LF, I do use CRLF. The reason is that CRLF is the standard of the Windows platform, which is the main developing platform for C# apps. Even in case of using newborn multiplatform .net Core or Xamarin, the CRLF should not bring any troubles cause the majority of modern text editors (if not all) easily support both LF and CRLF files.

**Line length (characters per line) and word wrap.**
Unfortunately there is no strict convention about the line length limit in C#. It is obvious that with the modern wide displays the popular 80 characters limit is too small. At the other hand, the huge limit would make a code harder to read. I decide to use 140 characters per line limit for the cases where I can't make lines shorter for some reason. I also assume that word wrap option in your text editor is enabled, cause I use very long lines for the multiline (/* */) comments.

**Environment (text editors, IDEs).**
It is funny enough, but the majority of solutions text of first chapters are written in Textastic application for an iPad:  
https://www.textasticapp.com/  
And tested with an online IDE called ideone.com:  
http://ideone.com/  
It is very convenient to use in a public transport during a rush hour or in any place where small tablet PC would be more comfortable to use than a laptop or desktop PC. You can even use a smartphone for the same task.
For the desktop developing though, I am using a newborn Visual Studio Code text editor with the power of new cross-platform .Net Core for compiling and running the code.  
https://code.visualstudio.com/  
https://www.microsoft.com/net/core  
And of course for the non-command-line, big projects or projects with graphic user interfaces I use Visual Studio 2015 Community and recently start using Visual Studio 2017 Community.

**Errata and feedback.**
People make mistakes. So do I. So if you found an error or typo in my code, or you know the better solution for the task, or if you have some questions, or just want to chat – feel free to contact me anytime.
