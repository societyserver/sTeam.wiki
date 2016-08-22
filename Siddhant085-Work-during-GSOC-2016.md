## This page gives an overview of the work done by Siddhant085 during Google Summer of code 2016.

### Summary
To understand my project you first need to understand what sTeam is. For that you can refer to the blog I wrote http://blog.fossasia.org/what-is-steam/

I started off small by fixing already existing bugs. There were multiple bugs with the edit command in the command line interface of sTeam. I extended the edit command to allow opening of multiple files as tabs in a vim editor. To provide users with more options and to make working on sTeam client easier I added the feature to open new files in steam directly from inside vim. I wrote a vim script to do this and communicated with the sTeam server through this script. My first major task was to implement a TLS connection between the sTeam command line client and the server. For this I had to understand the COAL protocol, which is a home grown protocol for sTeam. I improved the tooling for sTeam by adding in commandso work with groups from the steam-shell and to allow re-login from debug.pike. After this I did some cleaning up work by removing repeated code. The code for login was being repeated in different tools so I made a separate file containing all the common code and imported this in all the tools. I wrote an extensive help command describing every command for steam-shell and giving their syntax. There was some conceptual error in the steam-shell. Rooms and gates are the same but gothrough command was allowing the users to enter a gate but not a room, this was changed to enter command supporting both gates and room, I also changed the output of look command to not show gates and rooms as separate entities. 

The next two tasks were entirely new additions to the project. First I wrote a test suite to test the calls to COAL functions. Pike does not have any kind of testing framework so I had to design my own testing framework and write test cases to test the COAL function calls. This will help further development of sTeam as testing of new code becomes easier. The next addition was to write a linux command for sTeam. Steam tools were accessible only from the tools folder that got copied to a particular location on installation. Now on installation users can use the steam command from anywhere to access all the tools.

***

### 1. We have combined all the work into two branches.
The commits made by me in each branch can be seen here.
* 
[gsoc2016-societyserver-devel](https://github.com/societyserver/sTeam/commits/gsoc2016-societyserver-devel?author=Siddhant085)
* 
[gsoc2016-source](https://github.com/societyserver/sTeam/commits/gsoc2016-source?author=Siddhant085)

### 2. I wrote weekly blogs summarizing the work done during the week. 
All the blogs can be found at [blog.fossasia.org](http://blog.fossasia.org/author/siddhant-gupta/).  
The list in reverse chronological order is as follows.
  * [Testing, Documentation and Merging](http://blog.fossasia.org/testing-documentation-and-merging/)
  * [Writing linux commands](http://blog.fossasia.org/writing-linux-commands/)
  * [Testing Hero – II] (http://blog.fossasia.org/testing-hero-ii/)
  * [Testing Hero] (http://blog.fossasia.org/testing-hero/)
  * [Adding extensive help for sTeam] (http://blog.fossasia.org/adding-extensive-help-for-steam/)
  * [What is sTeam] (http://blog.fossasia.org/what-is-steam/)
  * [Re-login in debug.pike] (http://blog.fossasia.org/re-login-in-debug-pike/)
  * [Adding more functions to command line interface of steam-shell] (http://blog.fossasia.org/adding-more-functions-to-command-line-interface-steam-shell/)
  * [Writing vim scripts to open files in the steam structure] (http://blog.fossasia.org/writing-vim-scripts/)
  * [Implementing TLS in pike] (http://blog.fossasia.org/1546-2/)
  * [steam-shell: Two processes in one terminal] (http://blog.fossasia.org/two-process-one-terminal/)
  * [The Official Beginning] (http://blog.fossasia.org/the-official-beginning/)
  * [Google Summer of Code: A new beginning] (http://blog.fossasia.org/google-summer-of-code-a-new-beginning/)

### 3. A list of tasks covered and all the Pull requests related to each can be seen here


| Tasks                                          |  Issue | PR |
|----------------------------------------------------------|:-----:|:--------:| :------:| :-------: |
| Fix the edit script. | [Issue-34](https://github.com/societyserver/sTeam/issues/34)|[PR-36](https://github.com/societyserver/sTeam/pull/36)|  
| Extend edit command for multiple files. Each file opens in its own tab| [Issue-38](https://github.com/societyserver/sTeam/issues/38)|[PR-40](https://github.com/societyserver/sTeam/pull/40) | 
| Implementing TLS for COAL to make it COALS. |[Issue-47](https://github.com/societyserver/sTeam/issues/47)| [PR-50](https://github.com/societyserver/sTeam/pull/50) |
| Add the functionality to open files from inside vim|  [Issue-53](https://github.com/societyserver/sTeam/issues/53)| [PR-61](https://github.com/societyserver/sTeam/pull/61) |
| Write a plugin to make closing of files easier by closing the logs automatically.| [Issue-62](https://github.com/societyserver/sTeam/issues/62) | [PR-65](https://github.com/societyserver/sTeam/pull/65) |
| Add the command to create groups to steam-shell. | [Issue-68](https://github.com/societyserver/sTeam/issues/68) [Issue-97](https://github.com/societyserver/sTeam/issues/97) |[PR-77](https://github.com/societyserver/sTeam/pull/77) [PR-98](https://github.com/societyserver/sTeam/pull/98) |
| Add login command to allow relogin in debug.pike | [Issue-87](https://github.com/societyserver/sTeam/issues/87) | [PR-89](https://github.com/societyserver/sTeam/pull/89) |
| Remove repeated code used for login | [Issue-91](https://github.com/societyserver/sTeam/issues/91) | [PR-92](https://github.com/societyserver/sTeam/pull/92)|
| Add a detailed help command to make sTeam easier to use for new users. |  [Issue-30](https://github.com/societyserver/sTeam/issues/30) | [PR-95](https://github.com/societyserver/sTeam/pull/95) |
| Change gothrough to enter and allow them to enter rooms as well. | [Issue-96](https://github.com/societyserver/sTeam/issues/96) | [PR-99](https://github.com/societyserver/sTeam/pull/99)
| Change the output of look command and show rooms and gates under the same section | [Issue-100](https://github.com/societyserver/sTeam/issues/100) | [PR-101](https://github.com/societyserver/sTeam/pull/101) |
| Make steam tools accessible from everywhere |  [Issue-126](https://github.com/societyserver/sTeam/issues/126) [Issue-128](https://github.com/societyserver/sTeam/issues/128) [Issue-130](https://github.com/societyserver/sTeam/issues/130) [Issue-134](https://github.com/societyserver/sTeam/issues/134) | [PR-127](https://github.com/societyserver/sTeam/pull/127) [PR-129](https://github.com/societyserver/sTeam/pull/129) [PR-131](https://github.com/societyserver/sTeam/pull/131) [PR-135](https://github.com/societyserver/sTeam/pull/135) |
| Write test cases to keep the software error free. | [Issue-104] (https://github.com/societyserver/sTeam/issues/104) [Issue-107] (https://github.com/societyserver/sTeam/issues/107) [Issue-109] (https://github.com/societyserver/sTeam/issues/109) [Issue-110] (https://github.com/societyserver/sTeam/issues/110) [Issue-111] (https://github.com/societyserver/sTeam/issues/111) [Issue-113] (https://github.com/societyserver/sTeam/issues/113) [Issue-116] (https://github.com/societyserver/sTeam/issues/116) [Issue-118] (https://github.com/societyserver/sTeam/issues/118) [Issue-122] (https://github.com/societyserver/sTeam/issues/122) [Issue-124] (https://github.com/societyserver/sTeam/issues/124) | [PR-105] (https://github.com/societyserver/sTeam/pull/105) [PR-108] (https://github.com/societyserver/sTeam/pull/108) [PR-112] (https://github.com/societyserver/sTeam/pull/112) [PR-114] (https://github.com/societyserver/sTeam/pull/114) [PR-115] (https://github.com/societyserver/sTeam/pull/115) [PR-117] (https://github.com/societyserver/sTeam/pull/117) [PR-119] (https://github.com/societyserver/sTeam/pull/119) [PR-123] (https://github.com/societyserver/sTeam/pull/123) [PR-125] (https://github.com/societyserver/sTeam/pull/125) |
| Documentation. | [Issue-144](https://github.com/societyserver/sTeam/issues/144) | [PR-145](https://github.com/societyserver/sTeam/pull/145)
### 4. Scrum Reports
Daily scrum reports have been posted and discussed on #steam-devel on irc.freenode.net and a backup can be found on the [mailing list](https://groups.google.com/forum/#!forum/fossasia-steam)
### 5. Further Enhancements
* The testing framework needs to be improved
* More test cases needs to be added