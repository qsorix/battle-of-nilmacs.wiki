### Q: What Lua version should I use?
I'm using Lua 5.1.5 and everything I test runs fine under it. You may use whatever version you like. If it doesn't work, fixes are welcome.

### Q: Are the tournaments fair?
No. The game should be fun, not fair. There are many ways to win. You may write the best AI or kill others by exploiting a bug in the engine. It's up to you if you follow what seems right, or choose the dark side. All players got access to the same instructions as you did. All players have an equal start. In that sense, it is fair.

That said, there are some features in place that aim to make the game fair when the code otherwise could result in some bias. One example is the ability to set random generator's seed via command line, which allows repeating a tournament in case there are some objections to its result. Another thing is randomized activation of creatures during a turn, so no species is favoured over another.

### Q: How to print debug messages in my AI?
You need to disable the sandbox. By default AI is executed in a limited environment. See Game:create_sandbox. Add the functions you want there, or make global scope visible. I'll gladly accept patches that disables sandboxing with a command line option.

### Q: How (sth) works? Why can't I (sth else)?
Read the code of the engine. Understanding it is part of the challenge and a good way to increase your chances of winning! This is a tournament for programmers. You are a programmer, aren't you?

### Q: I have this idea...
Great! Contributions are welcome. Clone the repository, implement it, send me a pull request. Unit tests are mandatory. If you're lazy, you may create an issue and describe your idea, but keep in mind I'm a lazy guy too.

### Q: I've found a bug!
Duh, I've left it especially for you ;-). Please create an issue, even better a pull request with a fix.