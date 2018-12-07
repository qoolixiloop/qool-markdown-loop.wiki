<h1 align="center"> qool-markdown-loop.wiki </h1>
<h2 align="center"> How to add your video to YouTube and then embed it in your GitHub webpage </h2>


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Markdown Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR
> Here will you learn, how to add your video to YouTube and then embed it into your GitHub webpage. Please click the button below to read more.  

> <details>
> <summary> 📖  read more... </summary>
> ⏳  
>  
> In the first section, I am going to show you, how to add your video to your YouTube channel, get the needed URLs and allow your video to be embedded by another website. I made a few screenshots to get you to the right places, where you get what you need.  
>
> [Create your own YouTube-Channel and upload your Video][50]  
>
>In the second section, I am going to show you the needed code to embed your video into your GitHub webpage. The HTML code you are offered from YouTube, when uploading a video contains an iframe element, which unfortunately, will not be recoginized by GitHub's Markdown parser. We need therefore another solution.
>
> [Embed your YouTube Video hosted on YouTube into your GitHub-Webpage][51]  
>
> ⏳
>
> </details>


### 📸 Create your own Youtube-Channel and upload your Video
> Please click the button below to see some screenshots, which show you, where to click, to get your two needed URLs and to allow your video to be embedded by another website.  
> <details>
> <summary> 📖  please click to open the instructions </summary>
> 📸  
>  
> First, of course, you are going to need an account on YouTube. How to do this, is very nicely shown on this `wikihow` page.  
> https://www.wikihow.com/Make-a-YouTube-Account  
>
> Once an account exists, you can add your own video channel or channels to it. That should be straightforward. In case you need help, visit this google page.  
https://support.google.com/youtube/answer/1646861?hl=en  
>
> **A.1.)** Now, let us assume you have your account on YouTube created, added your own video channel and would like to upload your video to YouTube. In the upper left corner click the camera icon with the plus sign, and you will see the following image You can drag and drop your files into the window or click into the window and then select them from your filesystem.  
>  
> ![upload a video][8]  
>  
> **A.2.)** Next while the video is uploading you can add a Titel, Descriptions and Tags. While you are waiting you can also click the `advanced settings` button in the menu bar above, and change some default settings. Here you must e.g. make your video embeddable. This is also explained below at `B.7`.  
>  
> ![upload a video][9]  
>
> **A.3.)** When uploading is finished you get informed with the following image. This is your URL information you need, to embed the video in your GitHub website.  
>  
> ![upload a video][10]  
>
> **A.4.)**  If you click the `Embed` button, you get the HTML code with an iframe element. Unfortunately, this does not work out with Github's Markdown parser.  
>
> ![upload a video][11]  
>
> Next we will see how you can retrieve the needed URLs, if you missed to write it down during uploading. You will need one of them to embed your video into your markdown code. You will see in the next section, what's the difference between them.  
>
> **B.1.)** Log into your YouTube account.  
>  
> ![login to youtube][1]  
>  
> **B.2.)** Once logged in, first thing you see is a lot of content uploaded from other people. To get to your own creations, you need to click your `personal account` button in the  upper right corner. The window that opens contains a dropdown menu. Here, two items are useful: `My channel` and `YouTube Studio`.   
>  
> ![click my account button][2]  
>
> **B.3.)** We can get the needed information from `My channel`. After clicking it, this is what I see next. This is what I see on my channel. Let us assume, this is your channel and you want to embed your video about pair-programming and shell-sharing. You can just click on it.  
>  
> ![my channel][3]  
>
> **B.4.)** After clicking it, your video opens and you have your first URL shown above in the Browser's address bar. Copy/paste it in a text file, you will need it afterwards.  
>  
> ![my video, first URL][4]  
>
> **B.5.)** If you scroll down a bit you see on the left the `edit video` button.
> Click it to open the `YouTube Studio`.  
>
> ![edit button, to open youtube studio][5]  
>
> **B.6.)** With `YouTube Studio`, you can do a lot of stuff to improve your video, like adding background music, subtitles and so on. What we need now is the second URL in the upper right corner. Copy/paste it in a text file, you will need it afterwards.  
>  
> ![youtube studio, get second url][6]  
>
> **B.7.)** Next, you need to allow embedding your video, otherwise we just get an error message, when we click the link from within your GitHub page. To get there you need to open the advanced settings. At the bar above you see two buttons, `BASIC` and `ADVANCED`. Click `ADVANCED`, scroll down and then check the box to `allow embedding`.  
>  
> ![open advanced settings][7]  
>
> That's it. The next section shows, how to embed the video in your GitHub webpage.  
>
> 📸
> </details>


### 📺 Embed your YouTube Video hosted on YouTube in your GitHub-Webpage
> Please click the button below to see the video, showing a Tmate Shared Session between three Laptops. Two are starting a pair-programming session and one person is just watching.
>
> <details>
> <summary> 📖  please click to open the embedding instructions </summary>
> 📺  
>  
> **Version 1)** As mentionned before, unfortunately, the iframe element  will not work out in GitHub's Markdown webpages. The HTML code below is a workaround and will add a clickable picture, which opens your video on the YouTube webpage. You can of course change the width, height, and border of the image, or remove them. You can also make your own picture, load it into a folder `image` on GitHub, and access it with `picture\your_image_name.png`
>
> ```html  
> <p align="center">  
> <a href="https://www.youtube.com/watch?feature=player_embedded&v=4GonfNN4w0s" target="_blank">  
> <img src="http://img.youtube.com/vi/4GonfNN4w0s/0.jpg" alt="Tmate Pair-Programming" width="50" height="50" border="5" />  
> </a>  
> </p>  
> ```
>
> <p align="center">  
> <a href="https://www.youtube.com/watch?feature=player_embedded&v=4GonfNN4w0s" target="_blank">  
> <img src="http://img.youtube.com/vi/4GonfNN4w0s/0.jpg" alt="Tmate Pair-Programming" width="50" height="50" border="5" />  
> </a>  
> </p>  
>
> **Version 2)** This code has the same result as the one above. It opens your video on the YouTube webpage.
>
> ```html  
> <p align="center">  
> <a href="https://youtu.be/4GonfNN4w0s" target="_blank">  
> <img src="http://img.youtube.com/vi/4GonfNN4w0s/0.jpg" alt="Tmate Pair-Programming" width="50" height="50" border="5" />  
> </a>  
> </p>  
> ```
>
> <p align="center">  
> <a href="https://youtu.be/4GonfNN4w0s" target="_blank">  
> <img src="http://img.youtube.com/vi/4GonfNN4w0s/0.jpg" alt="Tmate Pair-Programming" width="50" height="50" border="5" />  
> </a>  
> </p>  
>
> **Version 3)** Now, this is the solution I actually prefer, when `iframes` will not be available. This opens just the video in the Browser in big format. There are no additional elements of the YouTube webpage visible. So it conveys or at least keeps some of the impression, to be still on your GitHub webpage.
>
> ```html  
> <p align="center">  
> <a href="https://www.youtube.com/embed/4GonfNN4w0s" target="_blank">  
> <img src="http://img.youtube.com/vi/4GonfNN4w0s/0.jpg" alt="Tmate Pair-Programming" width="50" height="50" border="5" />  
> </a>
> </p>  
> ```
>
> <p align="center">  
> <a href="https://www.youtube.com/embed/4GonfNN4w0s" target="_blank">  
> <img src="http://img.youtube.com/vi/4GonfNN4w0s/0.jpg" alt="Tmate Pair-Programming" width="50" height="50" border="5" />  
> </a>
> </p>  
>  
> That's it! I hope you enjoyed my tutorial, and it helps you add many instructive YouTube videos to your GitHub webpages. After a short break you might also want to click onto the `Links` section below, and see what else you could find useful. In case my tutorials help you to live your dream, you might also want to go to the `About Me` section or click the Paypal-button below and make me a thank you present. See you next time!
>  
> 📺  
>
> </details>


### 🌎 Links
> Please click the button below if you would like to navigate to another page of
this repository.
> <details>
> <summary> 📖 click me to see the links </summary>
> 🌎 
>
> [Markdown Code: Grip markdown viewer; How to access raw markdown files][1001]  
> [Markdown Wiki: Home][1002]  
> [Markdown Wiki: how to add a paypal button][1004]  
> [Markdown Wiki: how to add images][1005]  
> [Markdown Wiki: how to navigate your files in Browser using Grip markdown viewer][1003]  
>
> 🌎 
> </details>


### 💻 About me
> My name is Roland Benz, I live in Zurich, Switzerland and decided spontaneously to dedicate my time and knowledge to some projects on GitHub. By clicking the button below you will get all the necessary information with respect to hiring and donations.
>
> <details>
> <summary> 📖 please click me ... </summary>
>
> :dizzy:
>
> ##### Hiring and Collaboration
> There is a [personal repository][602] dedicated to hiring and collaboration. If you are located in Switzerland this is the place, where you can find some sort of CV and contact information.
>
> ##### Donations 
> The qoolixiloop repositories will constantly be filled with great content. This service to the general public comes as a huge effort from my side. In case you are a wealthy person or an executive of a big organization, not knowing, where to invest all the money that is pouring in, there is hope on the horizon. Below you will find my lonely and empty bank account, grateful and happy about any kind of attention. 
>
> :dizzy:
>
> <details>
> <summary> 📖 show details for a bank transfer </summary>
>
> :dizzy:
>
> Details for a bank transfer to my account   
> Informations pour un virement bancaire sur mon compte   
> Detalles para una transferencia bancaria a mi cuenta   
> Angaben für eine Überweisungen auf mein Konto   
>
> | :dizzy:                  | Details / Information / Detalles / Angaben  
> | :--------------------------- | :--------------------------------------- |   
> BIC (SWIFT-Code) of my bank | POFICHBEXXX   
> BIC (SWIFT-Code) de ma banque | POFICHBEXXX   
> BIC (SWIFT-Code) de mi banco | POFICHBEXXX 
> BIC (SWIFT-Code) meiner Bank |	POFICHBEXXX   
> :dizzy: | :dizzy: |
> Name/Adresse of my bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Switzerland   
> Nom et adresse de ma banque | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suisse   
> Nombre y dirección de mi banco | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suiza  
> Name/Adresse meiner Bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Schweiz   
> :dizzy: | :dizzy: |
> My account number (IBAN)   |  CH08 0900 0000 8007 4635 1   
> Mon numéro de compte |  CH08 0900 0000 8007 4635 1   
> Mi número de cuenta |  CH08 9000 0000 8007 4635 1   
> Meine Kontonummer (IBAN)   |  CH08 0900 0000 8007 4635 1   
> :dizzy: | :dizzy: |
> My name and address | Roland Benz, Felsber 2, 8052 Zurich, Switzerland   
> Mon nom et adresse  | Roland Benz, Felsber 2, 8052 Zurich, Suisse   
> Mi nombre y dirección | Roland Benz, Felsberg 2, 8052 Zurich, Suiza   
> Mein Name und Adresse  | Roland Benz, Felsberg 2, 8052 Zürich, Schweiz	 
>
> :dizzy:
> </details>
>
> </details>

<p align="center">
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ZJSNJNBGL8MVE&source=url" target="_blank">
  <img src="https://www.paypalobjects.com/en_US/CH/i/btn/btn_donateCC_LG.gif"/>
</a>  
</p>

------------------------
qoolixiloop, 7. Dec. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[1]: pictures/Youtube_1.png
[2]: pictures/Youtube_2.png
[3]: pictures/Youtube_3.png
[4]: pictures/Youtube_4.png
[5]: pictures/Youtube_5.png
[6]: pictures/Youtube_6.png
[7]: pictures/Youtube_7.png
[8]: pictures/Youtube_8.png
[9]: pictures/Youtube_9.png
[10]: pictures/Youtube_10.png
[11]: pictures/Youtube_11.png
[50]: #-create-your-own-youtube-channel-and-upload-your-video
[51]: #-embed-your-youtube-video-hosted-on-youtube-in-your-github-webpage


[//]: # (github.com links of 'Code: README.md' and 'Wiki: Home.md')

[101]: https://github.com/qoolixiloop/qool-helloworld-loop "qool-helloworld-loop"
[102]: https://github.com/qoolixiloop/qool-helloworld-loop/wiki "qool-helloworld-loop.wiki"
[201]: https://github.com/qoolixiloop/qool-angular2-loop "qool-angular2-loop"
[202]: https://github.com/qoolixiloop/qool-angular2-loop/wiki "qool-angular2-loop.wiki"
[301]: https://github.com/qoolixiloop/qool-awk-loop "qool-awk-loop"
[302]: https://github.com/qoolixiloop/qool-awk-loop/wiki "wikiqool-awk-loop.wiki"
[401]: https://github.com/qoolixiloop/qool-bash-loop "qool-bash-loop"
[402]: https://github.com/qoolixiloop/qool-bash-loop/wiki "wikiqool-bash-loop.wiki"
[501]: https://github.com/qoolixiloop/qool-c-loop "qool-c-loop"
[502]: https://github.com/qoolixiloop/qool-c-loop/wiki "qool-c-loop/wiki"
[601]: https://github.com/qoolixiloop/qool-cv-loop "qool-cv-loop"
[602]: https://github.com/qoolixiloop/qool-cv-loop/wiki "qool-cv-loop/wiki"
[701]: https://github.com/qoolixiloop/qool-git-loop "qool-git-loop"
[702]: https://github.com/qoolixiloop/qool-git-loop/wiki "qool-git-loop/wiki"
[801]: https://github.com/qoolixiloop/qool-java-loop "qool-java-loop"
[802]: https://github.com/qoolixiloop/qool-java-loop/wiki "qool-java-loop/wiki"
[901]: https://github.com/qoolixiloop/qool-linux-loop "qool-linux-loop"
[902]: https://github.com/qoolixiloop/qool-linux-loop/wiki "qool-linux-loop/wiki"
[1001]: https://github.com/qoolixiloop/qool-markdown-loop "qool-markdown-loop"
[1002]: https://github.com/qoolixiloop/qool-markdown-loop/wiki "qool-markdown-loop/wiki"
[1101]: https://github.com/qoolixiloop/qool-python-loop "qool-python-loop"
[1102]: https://github.com/qoolixiloop/qool-python-loop/wiki "qool-python-loop/wiki"
[1201]: https://github.com/qoolixiloop/qool-springboot-loop "qool-springboot-loop"
[1202]: https://github.com/qoolixiloop/qool-springboot-loop/wiki "qool-springboot-loop/wiki"
[1301]: https://github.com/qoolixiloop/qool-tmux-loop "qool-tmux-loop"
[1302]: https://github.com/qoolixiloop/qool-tmux-loop/wiki "qool-tmux-loop/wiki"
[1401]: https://github.com/qoolixiloop/qool-vim-loop "qool-vim-loop"
[1402]: https://github.com/qoolixiloop/qool-vim-loop/wiki "qool-vim-loop/wiki"
[1501]: https://github.com/qoolixiloop/qool-.vimrc-loop "qool-.vimrc-loop"
[1502]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki "qool-.vimrc-loop/wiki"


[//]: # (github.com links of all other 'Wiki: pages.md')

[303]: https://github.com/qoolixiloop/qool-awk-loop/wiki/awk-cheet-sheet
[304]: https://github.com/qoolixiloop/qool-awk-loop/wiki/bash-script-with-awk-to-learn-from-example
[403]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-to-learn-from-example
[404]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-template
[405]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-cheetsheet
[406]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-reference-cards
[703]: https://github.com/qoolixiloop/qool-git-loop/wiki/a-.gitignore-template
[704]: https://github.com/qoolixiloop/qool-git-loop/wiki/commands-and-graphical-representation
[903]: https://github.com/qoolixiloop/qool-linux-loop/wiki/sed-in-a-nutshell
[904]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-sed-to-learn-from-example
[905]: https://github.com/qoolixiloop/qool-linux-loop/wiki/grep-in-a-nutshell
[906]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-grep-to-learn-from-example
[907]: https://github.com/qoolixiloop/qool-linux-loop/wiki/cut-in-a-nutshell
[1003]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/browser-navigation-with-grip-running
[1004]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-paypal-button
[1005]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-images
[1006]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-a-youtube-video
[1303]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/pair-programming-with-tmate
[1304]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-cheet-sheet
[1305]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-start-up-script
[1503]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki/My-.vimrc-configruation-file-explained-in-detail


