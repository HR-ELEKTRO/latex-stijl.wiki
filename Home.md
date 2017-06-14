# Installatiehandleiding LaTeX voor docenten opleiding Elektrotechniek Hogeschool Rotterdam

Op deze Wiki wordt beschreven hoe je LaTeX kunt installeren en hoe je documenten die m.b.v. de LaTeX-stijl van de opleiding Elektrotechniek zijn opgemaakt kunt bewerken. 

## Installatie
Download en installeer de volgende programma's:

- [http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe](http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe)
- [https://downloads.atlassian.com/software/sourcetree/windows/ga/SourceTreeSetup-2.0.20.1.exe](https://downloads.atlassian.com/software/sourcetree/windows/ga/SourceTreeSetup-2.0.20.1.exe)
- [https://sourceforge.net/projects/texstudio/files/texstudio/TeXstudio%202.12.4/texstudio-2.12.4-win-qt5.6.2.exe/download](https://sourceforge.net/projects/texstudio/files/texstudio/TeXstudio%202.12.4/texstudio-2.12.4-win-qt5.6.2.exe/download)
- [http://gnuwin32.sourceforge.net/downlinks/coreutils.php](http://gnuwin32.sourceforge.net/downlinks/coreutils.php)
- [http://gnuwin32.sourceforge.net/downlinks/make.php](http://gnuwin32.sourceforge.net/downlinks/make.php)

Installeer alle programma's in hun default directories.

##Git
In deze Wiki gaan we ervan uit dat je [git](https://git-scm.com/) (een versiebeheer tool) gebruikt m.b.v. het programma [SourceTree](https://www.sourcetreeapp.com/).

Als voorbeeld laten we zien hoe je een lab-opdracht van het vak PVE12 kunt aanpassen.

Open je favoriete browser en ga naar het juiste git repository. In dit geval is dat [https://bitbucket.org/HR_ELEKTRO/pve12](https://bitbucket.org/HR_ELEKTRO/pve12).

Selecteer HTTPS in plaats van SSH, zie onderstaande figuur.

![Selecteer HTTPS in plaats van SSH](screen1a.png)

Klik op het download knopje links van HTTPS en klik op de knop Clone in SourceTree.

![klik op de knop Clone in SourceTree](screen2a.png)

Als het goed is opent nu het programma SourceTree. Kies een directory waar je het repository in wilt clonen. In mijn geval is dat `C:\BroJZ_git\HR_ELEKTRO\pve12`.

Klik vervolgens op de knop Clone in SourceTree.

![klik op de knop Clone in SourceTree](screen3a.png)

Klik nu op Working Copy en vervolgens op de knop Open in Explorer. Je kunt nu alle bestanden uit het repository op je eigen schijf zien.

![klik op de knop Working Copy in SourceTree](screen4a.png)

Dubbel klik op de `.tex` file die je wilt aanpassen. In dit voorbeeld is dit `Lab1.tex`. Als het goed is opent TeXstudio en kun je het de LaTeX code wijzigen en het document compileren.

In dit geval heb ik het versienummer aangepast.

![Edit in TeXstudio](screen5a.png)

Als je deze wijzigingen wilt committen en pushen naar bitbucket, dan ga je weer naar SourceTree klik je op Stage All.

![klik op Stage All in SourceTree](screen6a.png)

Vul een commit bericht in. In dit geval `Versie nummer aangepast (als demo)`. Zet een vinkje bij Push changes immediately to origin/master en klik op Commit. 

![klik op Stage All in SourceTree](screen7a.png)

Vergeet niet om de handleiding voor de LaTeX-stijl te lezen:
[https://bitbucket.org/HR_ELEKTRO/latex-stijl/downloads/Handleiding_LaTeX-stijl_HR_ebook.pdf](https://bitbucket.org/HR_ELEKTRO/latex-stijl/downloads/Handleiding_LaTeX-stijl_HR_ebook.pdf).