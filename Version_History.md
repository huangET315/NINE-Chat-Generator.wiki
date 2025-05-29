This page including version history for each big version (not including minor bug fix)

- [V 1.X](#V-1X)
    - [V 1.8](#v-18---async-the-future-update)
    - [V 1.7](#v-17---error--debug-update)
    - [V 1.6](#v-16---ui--hint-update)
    - [V 1.5](#v-15)
    - [V 1.4](#v-14)
    - [V 1.3](#v-13)
    - [V 1.2](#v-12)
    - [V 1.1](#v-11)

----
# V 1.X
## V 1.8 - Async the Future Update
- Added a pair of Setting commands: `startTyping` and `stopTyping`
    - They could be used to manually let a speaker start (and stop) typing without blocking other commands
- This is also an adaptation update that meant to prepare for the potential embed of this generator into MediaWiki
----
## V 1.7 - Error & Debug Update
- Added more detailed error report and basic error diagnosis
- Updated Play button logic, now it will have a instance debug run before actuall run, so any fatal error exist in script will be reported before actual run
----
## V 1.6 - UI & Hint Update
- Replace Function Hint with new Command Browser
    - See commands in categories
    - Click for a detailed introduction
- Remove Jump To's target input box
----
## V 1.5
- Added Emote feature and related function
    - Use Add Emote to upload an image
    - Use function [emote](https://github.com/huangET315/NINE-Chat-Generator/wiki/Functions#emote) to let speaker send emote / image
----
## V 1.4
- Added Function Hint feature
    - A new Hint Box has been added on the top of script section
    - It will show a simple description + an example
    - The style is pretty scribbled so please give me some feedback with this! You could find me in the Tribe Nine Forever discord or HuangET#1752
----
## V 1.3
- Temporary abandon "Export as video" feature, that requrie a fully rebuild on the animation system
- Added Jump To button
    - Click on a line number to select / manually input
    - Press Jump To, the animation will directly jump to that line and pause
    - Jump while playing is not intended and might not function as you would expect
----
## V 1.2
- Added Pause / Resume / Stop feature
- Added code line display
----
## V 1.1
- Added setPOV function