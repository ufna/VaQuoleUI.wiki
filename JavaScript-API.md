_All images can be opened with the orinal size by RMB -> "Open image in new tab"_

## Overview

Unlike other web UI solutions for UE4 VaQuoleUI plugin uses raw script code commands to control the UI. It is most powerfull and flexible approach that gives full control of web application.

I'm pretty sure that it's better to write your own macroses to build the script with parameters you want than meet a limitations of "supplied interface".


## Script Commands (game -> web UI)

Using `EvaluateJavaScript` node you can send JavaScript code to the web application and evaluate it. Because of asynchronous nature of VaQuoleUI plugin the return value of evaluated script can be received with the `FScriptEvalResult` event only.

Being queued script command generates the Uuid that can be used to match the evaluation event with previously sent command. See the example with notes below.

![](http://ufna.ru/github/vaquoleui/vaquoleui_js-eval.jpg)


## Script Events (web UI -> game)