1. Indent for scope properly
2. Comments are brief and to the point
3. Comment per method and class, others should be kept to a minimum
4. Networking and JSON methods should all be static
5. Anything that requires a specific parameter be final
6. Column limit (line width) is set to 100 under normal usage
7. If you have to use a block of code more then once and it is longer than 10 lines, make it a method
8. Declaration should be as close as possible to first usage 
9. Variable names do not have to follow a certain rule, but make them sensible and not super long
10. Constant variables (static final) should be all capital letters with underscores 
11. With variables camel casing is the way 
12. Java methods that handle GUI events should be named `on<item><action>()`, for example `onTakePictureBtnClicked()` or `onTeamNumPopupExit()`. (This makes it easy to find things in the sidebar)