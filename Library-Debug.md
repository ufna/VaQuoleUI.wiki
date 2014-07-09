## VaQuoleUILib debug

![We need to go deeper](http://ufna.ru/github/vaquoleui/deeper.jpg)

Qt-based plugin core (VaQuoleUILib project) contains one define that can make your life a bit easier.

Add `DEFINES += VA_DEBUG` to the project's qmake config and it will add:

* Web views will be opened as standart OS windows. You can control them outside the game and check their native Qt view.
* Internal debug output will be logged to a text file

It's a simple trick, but it can help a lot while you're debugging the system.