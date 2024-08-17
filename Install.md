[TOC]

# Installatiehandleiding LaTeX voor docenten opleiding Elektrotechniek Hogeschool Rotterdam

Op deze Wiki wordt beschreven hoe je LaTeX kunt installeren en hoe je documenten die m.b.v. de LaTeX-stijl van de opleiding Elektrotechniek zijn opgemaakt kunt bewerken.

## Installatie op een schoollaptop (zonder admin rechten)

We gaan alle applicaties installeren onder `C:\`.

### TeX Live installeren

Download TeX Live [hier](https://www.tug.org/texlive/acquire-netinstall.html). In deze handleiding is gebruik gemaakt van Tex Live 2022. De installatie wijst zichzelf. Je kunt "Installeer TeXworks front-end" uitvinken.

Na deze (lange) installatie moeten we het windows PATH aanpassen zodat andere applicaties LaTeX kunnen vinden.

Zoek op "environment" via het startmenu en klik op "Edit environment variables for your account."

Dubbelklik nu op "Path" in het bovenste venster.
Voeg het LaTeX-installatiepad toe aan de lijst. Dus in ons geval `C:\TexLive\2022\bin\win32`.

Nu is de installatie klaar.

Er zijn twee manieren die door verschillende collega's gebruikt worden om met LaTeX te werken:

- [TeXstudio](#markdown-header-texstudio-installeren) en [SourceTree](#markdown-header-sourcetree) - aangeraden voor beginners

- [Microsoft Visual Studio Code](#markdown-header-microsoft-visual-studio-code) - geschikt voor meer ervaren gebruikers

### TeXstudio installeren

Download de *portable* versie van [deze link](https://texstudio.org/#download).
Pak dit zip bestand uit in de map `C:\texstudio`.

Dubbelklik op "texstudio.exe" binnen de nieuwe map om te kijken of het werkt.

Als er later wordt gevraagd met welk programma je een `.tex`-bestand wilt openen, dan kun je hierbij TeXstudio kiezen.

N.B. Met de portable versie krijg je niet een "open with texstudio" optie in Windows. 
Je zult zelf eenmalig de koppeling moeten maken tussen `.tex`-bestanden en TeXstudio.

### git installeren

Je kunt nu via Liquit ook SourceTree installeren en de rest van de handleiding volgen.

### SourceTree

In deze Wiki gaan we ervan uit dat je [git](https://git-scm.com/) (een versiebeheer tool) gebruikt m.b.v. het programma [SourceTree](https://www.sourcetreeapp.com/).

Als voorbeeld laten we zien hoe je een lab-opdracht van het vak PVE12 kunt aanpassen. Dat is lekker veilig omdat dit vak niet meer bestaat :-).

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

Dubbel klik op het `.tex`-bestand die je wilt aanpassen. In dit voorbeeld is dit `Lab1.tex`. Als het goed is opent TeXstudio en kun je het de LaTeX code wijzigen en het document compileren.

In dit geval heb ik het versienummer aangepast.

![Edit in TeXstudio](screen5a.png)

Als je deze wijzigingen wilt committen en pushen naar bitbucket, dan ga je weer naar SourceTree klik je op Stage All.

![klik op Stage All in SourceTree](screen6a.png)

Vul een commit bericht in. In dit geval `Versie nummer aangepast (als demo)`. Zet een vinkje bij Push changes immediately to origin/master en klik op Commit. 

![klik op Stage All in SourceTree](screen7a.png)

Als om een wachtwoord wordt gevraagd moet je **niet** je BitBucket wachtwoord gebruiken maar een zogenoemd App password aanmaken. Zie: [https://bitbucket.org/account/settings/app-passwords/](https://bitbucket.org/account/settings/app-passwords/).

## Installatie op een desktop (met admin rechten)

Download en installeer de volgende programma's:

- [http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe](http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe)
- [https://www.sourcetreeapp.com/](https://www.sourcetreeapp.com/)
- [https://texstudio.org/](https://texstudio.org/)
- [http://gnuwin32.sourceforge.net/downlinks/coreutils.php](http://gnuwin32.sourceforge.net/downlinks/coreutils.php)
- [http://gnuwin32.sourceforge.net/downlinks/make.php](http://gnuwin32.sourceforge.net/downlinks/make.php)

Installeer alle programma's in hun default directories.

## Microsoft Visual Studio Code

Daniël zegt: ik gebruik tegenwoordig Visual Studio Code voor LaTeX documenten. Dit heeft diverse voordelen zoals geïntegreerde git manager, preview in je browser met synchronisatie, en een betere (IntelliSense) autocomplete dan TeXstudio heeft.

### Installatie Microsoft Visual Studio Code met LaTeX extensies

Zorg ervoor dat LaTeX commando’s en git commando’s in het windows PATH staan. Dit is uitgelegd in [TexStudio Installeren](#markdown-header-tex-live-installeren).

Installeer [Visual Studio Code](https://code.visualstudio.com/). Installeer binnen Visual Studio Code, latex workshop extensie, git graph en eventueel een markdown extensie

![Visual Studio Code met de benodigde extensies](vscode01.png)

Open de folder waar al je git repos staan (ctrk-k en daarna ctrl-o, of via File menu)

In de Explorer (bovenste icoontje) ga naar je .tex bestand en open het. Hierna verschijnt een nieuw icoontje (onderin), TeX waar je verschillende actie kunt doen, zoals bouwen, preview venster openen etc.

![Links het TeX menu, rechts een live weergave. Heen en weer posities vinden werkt ook](vscode02.png)

Met behulp van het derde icoontje aan de linkerkant "source control", kun je alle git repo’s bijhouden/updaten etc.

![Source Control menu. Voor elke repo kun je zien of er lokale of remote veranderingen zijn](vscode03.png)

![Git Graph extensie, laat alle commits handig zien](vscode04.png)

Onder settings->extensions->LaTeX zijn een aantal dingen die handig zijn:

- Intellisense -> Packages: Extra, meeste dingen worden al door intellisense aangevuld, maar niet extra packages. Wil je dit wel moet je het even toevoegen. Tot nu toe miste ik alleen siunitx.
- Latex Workshop: Show Context Menu, dan kun je ook met rechtermuisknop wat commando’s vinden.

Daniël zegt: Ik gebruik BitBucket met [ssh-keys](https://bitbucket.org/account/settings/ssh-keys/) wat mooi werkt. Harry merkt op: Als alternatief kun je ook een [App password](https://bitbucket.org/account/settings/app-passwords/) aanmaken.

Tot slot zegt Daniël, voor de echte Nerds: Ik gebruik ook de Remote WSL extensie, zie [Developing in the Windows Subsystem for Linux with Visual Studio Code](https://code.visualstudio.com/docs/remote/wsl). Zodat ik in een Linux omgeving kan werken op een Windows machine.

Erwin heeft ook nog een goede tip: In Visual Studio Code is er een extra extensie te downloaden genaamd: "ltex". Dat combineert het programma Languagetool met LaTeX. Languagetool is een spellingschecker, maar het controleert tevens op grammatica. Daarnaast kan het ook stijlvormen in de tekst verbeteren. Hier maak ik dankbaar gebruik van.

Bij het gebruik van Visual Code moet het root document aangegeven worden met het commando: `% !TEX root = filename.tex`. Dit is nodig omdat het `\documentclass`-commando in het bestand style_nl_NL.tex of style_en_US.tex staat.

Een lijst met keyboard Shortcuts vind je hier: [https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile).

# Handleidig HR-ELE LaTeX-stijl

**Vergeet niet om de handleiding voor de LaTeX-stijl te lezen:**
[https://bitbucket.org/HR_ELEKTRO/latex-stijl/downloads/Handleiding_LaTeX-stijl_HR_ebook.pdf](https://bitbucket.org/HR_ELEKTRO/latex-stijl/downloads/Handleiding_LaTeX-stijl_HR_ebook.pdf).