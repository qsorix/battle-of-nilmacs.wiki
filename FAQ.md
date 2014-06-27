### Q: What Lua version should I use?
I'm using Lua 5.1.5 and everything I test runs fine under it. You may use whatever version you like. If it doesn't work, fixes are welcome.

### Q: Are the tournaments fair?
No. The game should be fun, not fair. There are many ways to win. You may write the best AI or kill others by exploiting a bug in the engine. It's up to you if you follow what seems right, or choose the dark side. All players got access to the same instructions as you did. All players have an equal start. In that sense, it is fair.

That said, there are some features in place that aim to make the game fair when the code otherwise could result in some bias. One example is the ability to set random generator's seed via command line, which allows repeating a tournament in case there are some objections to its result. Another thing is randomized activation of creatures during a turn, so no species is favoured over another.

### Q: Can I really exploit bugs?
Yes... Kind of. Depends who runs the tournament. So assuming it is me. If your exploit still allows everyone else to do the same type of an exploit, I'm fine with that. On the other hand, should your exploits break the game (e.g. turns stop to run), I will not be pleased and may decide to drop your code. If you do something that prevents other players from running, I may consider it a critical bug that needs to be fixed in order to run the tournament... The rules for the dark side are yet to be written.

If in doubt, ask the guy who runs the tournament for you.

### Q: There's only one run, what if I would won on a rerun?
There's just one run. I'm not aware of any type of a competition on this planet that is ultimately fair and always the best one wins. It's a game, enjoy the play, don't think about winning.

Note that the seed is hardcoded in the tournament.sh script. If you're unlucky, blame the random number generator.

### Q: How to print debug messages in my AI?
You need to disable the sandbox. By default AI is executed in a limited environment. See Game:create_sandbox and follow the code.

### Q: Are you going to change (sth) before the tournament?
I want you to be able to test your strategy on the same code that will be used to run it. I will not change any game-balance related parameters, like energy costs, turn costs, initial energy pool etc. I may do some fixes to address performance issues, but only such that will not impact game's behaviour as seen by the Nilmacs, so it should not impact your strategy... unless you're exploiting some bug I have not noticed yet. :)

### Q: How (sth) works? Why can't I (sth else)?
Read the code of the engine. Understanding it is part of the challenge and a good way to increase your chances of winning! This is a tournament for programmers. You are a programmer, aren't you?

### Q: I have this idea...
Great! Contributions are welcome. Clone the repository, implement it, send me a pull request. Unit tests are mandatory. If you're lazy, you may create an issue and describe your idea, but keep in mind I'm a lazy guy too.

### Q: I've found a bug!
Duh, I've left it especially for you ;-). Please create an issue, even better a pull request with a fix.