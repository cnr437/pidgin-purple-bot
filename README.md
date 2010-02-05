**English** | [Türkçe](README.tr.md)

# A Chat Bot for Pidgin

*February 5, 2010* · bot, dbus, pidgin, python, qt

---

This bot is a project I had slowly started writing in Python. I integrated it with Pidgin over D-Bus and developed it a little. It has some small gaps, but I wanted to add it here as a resource for Python beginners, for both D-Bus and OOP. It has been sitting on SourceForge by itself for 4-5 months anyway :)

[http://sourceforge.net/projects/purple-bot](http://sourceforge.net/projects/purple-bot)

![bot_1](images/bot_1.png)

This is the main window. It lists the people currently online in Pidgin and lets you pick from them. At the bottom there is a window that shows the conversations between the bot and the person, and the start-stop buttons on its right start and stop the bot. With the built-in intelligence editor you can shape the bot's brain your way and decide what it answers to what.

![bot_2](images/bot_2.png)

Sample conversations between the bot and someone are shown above.

![bot_3](images/bot_3.png)

And this is the intelligence editor. The + and - buttons on the right add or remove answers and queries. The "!random" query at the top kicks in when the bot has no matching query in memory, and gives one of the answers below it at random.

You can download the files and the code from SourceForge, or from the link below.

`purplebot_v4.zip` (the original link is dead, still looking for the file)<!-- purplebot_v4.zip -->

---

*This post was first published in Turkish on my personal blog on February 5, 2010, titled “Pidgin Purple Bot”. It was moved here and translated into English later. The date of the first commit is the original publication date.*
