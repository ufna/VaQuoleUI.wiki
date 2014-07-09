Current version of VaQuoleUI is based on [QWebView widget](http://qt-project.org/doc/qt-5/QWebView.html) that uses Webkit1 to render web pages. It has its own limitations, inherited by my plugin. On the other side, some features are ignored by me because I see no reasons to implement them (contact me if you do).

* HTML5 audio is not supported yet. However, video (even with audio) works fine - you can test it with Youtube videos. _In this case audio is controlled on the Engine side as a reaction on JavaScript events_ (it's even better).

* JavaScript modal popups will be ignored (alert, confirm, etc. dialogs)

* Links with `target="_blank"` attribute won't be opened

Once [QtWebEngine](http://qt-project.org/wiki/QtWebEngine) will be released, I'll use it instead of Webkit1.