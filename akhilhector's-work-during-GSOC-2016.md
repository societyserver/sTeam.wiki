This page gives an overview of the work done by [akhilhector](https://github.com/AkhilHector) during Google Summer of code 2016 for the org FOSSASIA.

### Project Summary
`sTeam-web-interface` or `sTeam-web-UI` is a web application built on top of the steam's REST api's written in pike language. The web interface is an angular application. The web interface is basically a collaboration platform that helps users to collaborate on different levels. So during the course of GSOC, my idea was to use the REST api's and rewrite the web interface in such a way that there is broader design sense, simple UI and maximum UX.
So the following are the features that have been implemented newly to the web interface : 

- A new flat UI
- Support to mp3's and other mime types
- A new audio player
- A new video player that supports the concept of playlists
- A redesigned text editor that can be used for editing documents
- A new PDF viewer
- Support for creation of rooms
- Support for creation of containers
- Support for creation of empty documents
- Support for uploading files to the interface

So the above can be considered as remarkable or notable features during the work period. The web interface is an extension to `sTeam`. So the web interface is not a separate application but a part of `sTeam`. The deployment of the application is supported with the help of `sTeam's` http server. Using ftp the files were uploaded to `sTeam` and then it looks after serving those files.

### Scrum Reports
All the scrum reports were posted at the IRC group `#steam-devel` on freenode channel. The scrum reports were posted on a daily basis that addressed three simple questions : 

- What did you do yesterday ?
- What are you going to do today ?
- Did you face any issues ?

The scrum reports are also available on the google groups mailing list [FOSSASIA-sTeam](https://groups.google.com/forum/#!forum/fossasia-steam)

### Commits
Below are the list of commits made to the master branch of the repository [sTeam-web-UI](https://github.com/AkhilHector/sTeam-web-UI).

`NOTE` : For the entire work period the code has been pushed to this repository alone as a result there are no PR's made to other branches.

| Commit SHA| Message |
|-----------|:-----------------------------------------------:|
| [d7f18fc](https://github.com/AkhilHector/sTeam-web-UI/commit/d7f18fc29937f7438d73a15687189c61c7a7871a) | Updated the templates and the workspace controller |
| [2f4dedb](https://github.com/AkhilHector/sTeam-web-UI/commit/2f4dedbec1c64335c0edae0493b00766e1392538) | Updated the options template with another substate for creating empty documents |
| [c780618](https://github.com/AkhilHector/sTeam-web-UI/commit/c780618f73750ca0eeb6529e7e2453490196d007) | Updated the options template with another substate for creating rooms |
| [17f74b6](https://github.com/AkhilHector/sTeam-web-UI/commit/17f74b6fecaa7a228a0e8d5ef6b1c4023412c7b6) | Updated the options template with another substate for creating containers |
| [0c8b9f5](https://github.com/AkhilHector/sTeam-web-UI/commit/0c8b9f53dd0474574919b399f5bbf816f73e903a) | Updated the options template with another substate for creating a container |
| [85ed732](https://github.com/AkhilHector/sTeam-web-UI/commit/85ed73280453d9c5df24cc300f4f13e33f08d97a) | Updated the options template and added new controller to the workarea |
| [8b5f0cc](https://github.com/AkhilHector/sTeam-web-UI/commit/8b5f0cc45f7f6cdab8bef58abd5da4d468754415) | Added a test state for uploading files to the interface and replaced the modal mechanism for submission of forms |
| [bc7998e](https://github.com/AkhilHector/sTeam-web-UI/commit/bc7998e00e31fefa6a86929877dd03b599e0eeaa) | Made changes to the workspacelist and controller with regard to navigation |
| [dabc7bb](https://github.com/AkhilHector/sTeam-web-UI/commit/dabc7bbafe7398c1456fa90aa0b5752e01f141ad) | Updated the register page within the jumbotron |
| [03ea813](https://github.com/AkhilHector/sTeam-web-UI/commit/03ea813f99eb663c6ce6a3cf8f6f6f408542f042) | Removed the HTML for old list |
| [55d6def](https://github.com/AkhilHector/sTeam-web-UI/commit/55d6def1ba73b4092b2d4ee592392f495e4e8236) | Gave a new look to the items list with updated menu style for different text files and room and container items |
| [a78a40f](https://github.com/AkhilHector/sTeam-web-UI/commit/a78a40ff5a842dde590af44a2d27b5f123516d01) | Gave a new look to the items list with updated menu style for pdf item |
| [b3c756f](https://github.com/AkhilHector/sTeam-web-UI/commit/b3c756f14d6c423777e042fad6d9b5c8ce428b40) | Gave a new look to the items list with updated menu style for image item |
| [7c2f5a8](https://github.com/AkhilHector/sTeam-web-UI/commit/7c2f5a858f4da3a5e2d78db6cdc26df66701d1db) | Gave a new look to the items list with updated menu style for video item |
| [2417878](https://github.com/AkhilHector/sTeam-web-UI/commit/2417878084a7608f3b728fc2f11d067200cc3da5) | Gave a new look to the items list with updated menu style for audio item |
| [2545add](https://github.com/AkhilHector/sTeam-web-UI/commit/2545add35bea5f1c6797f049f4520b36306b2e39) | Updated the items list with audio and video file icons, modified the CSS accordingly |
| [6485af3](https://github.com/AkhilHector/sTeam-web-UI/commit/6485af31ccac78da7c5b42ceeaaad16217b165e4) | Updated the UI for items list in the private area |
| [c55cc1f](https://github.com/AkhilHector/sTeam-web-UI/commit/c55cc1fc5b1e434691d55707da41800256c035fe) | Removed the temporary newUI folder |
| [50087ea](https://github.com/AkhilHector/sTeam-web-UI/commit/50087eadce6d55b68c7bd8f353796928599f701c) | Made changes to the login page |
| [7fde475](https://github.com/AkhilHector/sTeam-web-UI/commit/7fde47572b5138f55df4055e67ed9e162cea5b02) | Gave provision for saving the docs using the text editor |
| [e95265e](https://github.com/AkhilHector/sTeam-web-UI/commit/e95265ee65d8c46a6b0304eff426b13e4d27e0be) | Added the fifth component, the text angular text editor |
| [7b1f324](https://github.com/AkhilHector/sTeam-web-UI/commit/7b1f324b3563a66f9a770737d2c3619fc0587b38) | Added an alert for mimetypes that come under unknown category |
| [f4c65f4](https://github.com/AkhilHector/sTeam-web-UI/commit/f4c65f4d446e4841d4d9f6d74d5be779d4339272) | Added the fourth component, the video player |
| [34cb4b1](https://github.com/AkhilHector/sTeam-web-UI/commit/34cb4b17b42fc767d78ca63a2de67198997b693f) | Added the basic video player component |
| [83f8418](https://github.com/AkhilHector/sTeam-web-UI/commit/83f8418d6841af5779dfc4534cd7c383d4a0cae3) | Added libraries and boilerplate for video player component |
| [9fe414a](https://github.com/AkhilHector/sTeam-web-UI/commit/9fe414a05250b16c665f848244a9b9208ec5b9ab) | Added third component to the interface, the image viewer |
| [c289dac](https://github.com/AkhilHector/sTeam-web-UI/commit/c289dacd610b3cdf569b533d11e6383d7148fe69) | Added second component to the interface, the audio player |
| [71161bc](https://github.com/AkhilHector/sTeam-web-UI/commit/71161bc27d7c52327c3356db110524f9288e1c80) | Added first component to the interface the pdf viewer |
| [8009e08](https://github.com/AkhilHector/sTeam-web-UI/commit/8009e086b3d330bc8b406d5ce8e0cd5a1a0ae0e0) | Changed list of options |
| [a8b728d](https://github.com/AkhilHector/sTeam-web-UI/commit/a8b728d266330bcd239260ff5100ab2f9d8289bb) | The web interface allows creation of containers |
| [4853007](https://github.com/AkhilHector/sTeam-web-UI/commit/485300785ce0614696fb24d0c708091da917c758) | The web interface allows creation of Rooms |
| [d9eccac](https://github.com/AkhilHector/sTeam-web-UI/commit/d9eccacc2e98fc0c9bc96353d30ec45a14dd0292) | Added feature for adding empty documents to the interface |
| [67dd19c](https://github.com/AkhilHector/sTeam-web-UI/commit/67dd19c9de2a7dec60cd63e7135c1868834ee4eb) | NewUI is ready to use, individual components must be ported and added to the interface |
| [db72de0](https://github.com/AkhilHector/sTeam-web-UI/commit/db72de07c3ad1559f0988278e9d6767a3edc57e5) | Started porting the UI, initial markups converted |
| [156a0a5](https://github.com/AkhilHector/sTeam-web-UI/commit/156a0a512bd720d646d4016c4835db17940e7684) | Updated the bower package and changed the API uri |
| [6bb21e8](https://github.com/AkhilHector/sTeam-web-UI/commit/6bb21e8ce7a0372ef914afaec7aa7298a1858405) | Changed  to  and  to |
| [55fdbff](https://github.com/AkhilHector/sTeam-web-UI/commit/55fdbffbd44abf11a06de64a1e5e581a22d639a0) | Updated bower.json |
| [ed65ee4](https://github.com/AkhilHector/sTeam-web-UI/commit/ed65ee4cabc922bb3e9b23d71835f87c7b06692a) | Added image viewer component, updated README and styles |
| [1806109](https://github.com/AkhilHector/sTeam-web-UI/commit/1806109bc0d54e1fbe071868dffe444af1096a43) | Updated styles for supporting the video player component |
| [3958584](https://github.com/AkhilHector/sTeam-web-UI/commit/3958584cef9178976482c1d3ce0c61363fba1d8a) | Updated gitignore, added a new video player component |
| [38f7cc4](https://github.com/AkhilHector/sTeam-web-UI/commit/38f7cc4c614d030c9b301354aa1356517470f5ad) | Initialized the video player component |
| [04d22ca](https://github.com/AkhilHector/sTeam-web-UI/commit/04d22ca2fdb7cc1d8adb354025c0a8aae90c086f) | Completed the audio player component |
| [028b17d](https://github.com/AkhilHector/sTeam-web-UI/commit/028b17de0354b409013c7af96558862e960cf884) | Attached form options for the audio player |
| [33ef41c](https://github.com/AkhilHector/sTeam-web-UI/commit/33ef41ca9f620f81eb490bea88c23e7cfb71096c) | Created an audio playing component |
| [329e8db](https://github.com/AkhilHector/sTeam-web-UI/commit/329e8db96e05600a1a64c60d303f777a5111b265) | Updated the dropObj directive |
| [9d48615](https://github.com/AkhilHector/sTeam-web-UI/commit/9d486156dae953dc564bbf6523cb60cf2eaa79af) | Added a uuid creation object to dragObj directive |
| [25d3302](https://github.com/AkhilHector/sTeam-web-UI/commit/25d3302c07538cba3b0d1c973df965e116054bce) | Updated dropObj directive in order to emit drop events |
| [9c24831](https://github.com/AkhilHector/sTeam-web-UI/commit/9c2483178099546d1ba9e53e621601afef9c16a7) | Updated dragObj directive in order to emit drag events |
| [85f780f](https://github.com/AkhilHector/sTeam-web-UI/commit/85f780f6614ce8e5e17f60deb304c39ec16b721e) | Added empty directives for dropping and dragging rooms/documents |
| [2b6a323](https://github.com/AkhilHector/sTeam-web-UI/commit/2b6a323e51283c47d62049780ef5fd191e9baf40) | Added a mediaplayer controller to the workspace |
| [8582fa6](https://github.com/AkhilHector/sTeam-web-UI/commit/8582fa6a1ab77b20a2cd636d6a46d97e24532552) | Initialized modules for adding support for viewing images and playing mp3's |
| [9fd3d50](https://github.com/AkhilHector/sTeam-web-UI/commit/9fd3d50ded9a239afd148790f59d70fcd52fd13e) | Added editor options for fixing the icons issue |
| [00db3ae](https://github.com/AkhilHector/sTeam-web-UI/commit/00db3ae93e2f90a225b69a428bf0cc4d267120a9) | Added lightbox, a component for viewing images |
| [22293a9](https://github.com/AkhilHector/sTeam-web-UI/commit/22293a99543b045ff4677430eacdd4bbdb7c01bd) | Updated the editor's options |
| [c1de942](https://github.com/AkhilHector/sTeam-web-UI/commit/c1de9427c10b60af19b62673cb4c65c538b2321c) | Added a new pdfviewer component to the new UI |
| [4eae12e](https://github.com/AkhilHector/sTeam-web-UI/commit/4eae12e2ab95fd7afcfe15b0f88677209e20a4fd) | Updated newUI/components and added media queries styles/spinner.css |
| [86680bd](https://github.com/AkhilHector/sTeam-web-UI/commit/86680bd67ccb4917ece4f2168ad9574277aa2fb8) | Updated styles/spinner.css |
| [a10ca02](https://github.com/AkhilHector/sTeam-web-UI/commit/a10ca02f2a5e45bf96990494e436cb3270763026) | Added basic elements and roomItem classes to styles/spinner.css |
| [838b80a](https://github.com/AkhilHector/sTeam-web-UI/commit/838b80ae176ebe0a3895ffc5f1f6ef37c03a88c1) | Completed the editor part, updated styles/spinner.css |
| [3bcf63c](https://github.com/AkhilHector/sTeam-web-UI/commit/3bcf63c46c39efb275f3555feab480b63cc7179e) | Added third component for editing files and updated styles/spinner.css |
| [2d46730](https://github.com/AkhilHector/sTeam-web-UI/commit/2d4673089e30d2ca11f41a0ec3cf1c161f1fb148) | Added comments box to the new UI and some minor corrections |
| [5e7d47d](https://github.com/AkhilHector/sTeam-web-UI/commit/5e7d47d613c598446b1855f429473b1ba2e0ba77) | Updated the new UI |
| [ccd0264](https://github.com/AkhilHector/sTeam-web-UI/commit/ccd0264d69cce3c80e058770b9da43a4645878f7) | Created a new directory newUI, New UI components will go there |
| [c7db4d1](https://github.com/AkhilHector/sTeam-web-UI/commit/c7db4d1f9c3e5da936945914a44e31fb27f8d8ab) | Typo correction and adding the editor config to router |
| [e10ab20](https://github.com/AkhilHector/sTeam-web-UI/commit/e10ab203ee078b34d416fedd2e391517fbb3598e) | Seperated register view from login, updated the handler for completing the signup process |
| [7ef0680](https://github.com/AkhilHector/sTeam-web-UI/commit/7ef0680521e46fb118d5017a606998bad3c30ea9) | Updated templates/login.html and added registerCtrl |
| [d6b7834](https://github.com/AkhilHector/sTeam-web-UI/commit/d6b783490de873daa631ce4a7254d5a689a1c18f) | Added fileapi options to the handler |
| [4e576e6](https://github.com/AkhilHector/sTeam-web-UI/commit/4e576e64139644d4f5283256fd1206e8397f2232) | Added fileapi to the handler |
| [87e4730](https://github.com/AkhilHector/sTeam-web-UI/commit/87e4730ec30dd87d4393ab11610f1a86336ff6f3) |Removed the directive and service from workarea Controller and pushed them to directives/ and services accordingly |
| [6197e18](https://github.com/AkhilHector/sTeam-web-UI/commit/6197e1819c675261fc12b5db7424ac27d68cb8ac) | Added another child view 'editor' for the workarea.detailed state |
| [22e3e06](https://github.com/AkhilHector/sTeam-web-UI/commit/22e3e06c43add6dc33929547e6871b11a861cb3a) | Updated workspaceEditorCtrl, gave support for Texangular and modified views/ and styles/ |
| [e9e8f70](https://github.com/AkhilHector/sTeam-web-UI/commit/e9e8f70477b9a7014a621ae6f79a95d1e2eb6442) | Updated WorkspaceEditorCtrl, added editor options with respective icon support |
| [3540185](https://github.com/AkhilHector/sTeam-web-UI/commit/3540185bde0398148dbfb6ae29886da0358a8692) | Removed documentCtrl and Intialized editor controller to workspace area |
| [8f7bba5](https://github.com/AkhilHector/sTeam-web-UI/commit/8f7bba526fbd6e3c2bd640f08094cbe1db3e5434) | Added a basic comments controller for integrating comments to the web interface |
| [3ddf6e4](https://github.com/AkhilHector/sTeam-web-UI/commit/3ddf6e430a6f58c1b2f0666d3f514958a190b003) | Work from AkhilHector before GSOC 2016 |

### Blogs
- [Writing mime-type handlers in Angular](http://blog.fossasia.org/writing-mime-type-handlers-in-angular/)
- [Managing multiple states with ui.router](http://blog.fossasia.org/managing-multiple-states-with-ui-router/)
- [Nested views and templates in Angular](http://blog.fossasia.org/nested-views-and-templates-in-angular-gsoc-2016-fossasia/)
- [Integrating `textAngular` to Angular applications](http://blog.fossasia.org/author/akhil-pandey/)
- [Developing a pdf viewer in AngularJs](http://blog.fossasia.org/developing-a-pdf-viewer-in-angularjs/)
- [Unit testing angular applications with `jasmine`](http://blog.fossasia.org/unit-testing-angular-applications-with-jasmine/)
- [Angular API testing with `frisby` and `jasmine-node`](http://blog.fossasia.org/angular-api-testing-with-frisby-and-jasmine-node/)
- [Developing Image Viewer in Angular JS](http://blog.fossasia.org/developing-image-viewer-in-angular-js/)
- [Developing Audio & Video Player in Angular JS | sTeam-web-UI | sTeam](http://blog.fossasia.org/mediaplayer-angularjs/)
- [Drag and Drop directives in Angular Js | sTeam-web-UI | sTeam](http://blog.fossasia.org/drag-and-drop-directives-in-angular-js/)
- [The three C’s of Javascript](http://blog.fossasia.org/the-three-cs-of-javascript/)
- [LearnJS](http://blog.fossasia.org/learnjs/)
- [The beauty of Directives, Transclusion in Angular JS](http://blog.fossasia.org/the-beauty-of-directives-transclusion/)
- [Promises, REST API’s & Angular JS](http://blog.fossasia.org/promises-rest-apis/)
- [Factories, Services and Controllers](http://blog.fossasia.org/factories-services-and-controllers/)

### Outcome of the Project
`sTeam-web-UI` or the web interface for steam allows users to collaborate on different levels. So in an attempt to rewrite the web interface the ultimate goal is to provide simple yet powerful web application that harnesses the best out of steam's `REST` api. The user's who use the collaboration platform now can easily :

- Create a room/document/container/object
- Edit documents using the new text editor
- View documents using the PDF viewer
- Listen to mp3
- Listen to mp4

Ultimately the aim of this project is give user more feasibility for the user to do the afore mentioned actions, unlike the previous web interface which lacked UI/UX, design sense and uniformity the new web interface gives the user with a clean UI and the ability to interact and perform the operations better.

### Screen shots
Below are the screen shots of the user interface : 

![1](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc1.png)

![2](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc2.png)

![3](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc3.png)

![4](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc4.png)

![5](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc5.png)

![6](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc10.png)

![7](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc6.png)

![8](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc7.png)

![9](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc8.png)

![10](https://raw.githubusercontent.com/AkhilHector/www.akhilhector.com/master/blog/gsocimg/gsoc9.png)

### Further to be implemented
- The Groups must be accessible as click able items so that the user can enter into the groups.
- The signup api has to be modified a little bit to ensure the process is working properly
- Adding contact page and Forgot password page to the application
- Adding profile options to the user's settings