# Installatiehandleiding LaTeX voor docenten opleiding Elektrotechniek Hogeschool Rotterdam

Op deze Wiki wordt beschreven hoe je LaTeX kunt installeren en hoe je documenten die m.b.v. de LaTeX-stijl van de opleiding Elektrotechniek zijn opgemaakt kunt bewerken. 

## Installatie

Op vaste PC's kun je admin rechten aanvragen maar op laptops gaat dit niet. 
Wat volgt is een installatie handleiding om zonder admin rechten toch alle tools te gebruiken.

### installatie op een schoollaptop (zonder admin rechten)
We gaan alle applicaties installeren onder 1 map.
Als eerste maken we op de C:\ een map aan genaamd "Files".
Binnen C:\Files kunnen we de overige applicaties gaan installeren.

#### Texlive installeren
Download de texlive 2018 iso [hier](https://hrnl-my.sharepoint.com/:u:/r/personal/versd_hr_nl/Documents/Documents/texlive.iso?csf=1&web=0&e=CQEG57).
We gebruiken deze oudere iso om compatabiliteitsproblemen te voorkomen met tabellen.

Mount het gedownloade 'texlive.iso' bestand door met de rechtermuisknop er op te drukken, en mount te kiezen.

![Kies mount](texlive_mount.png)

Dit opent een nieuwe DVD Drive , dubbelklik nu op 'install-tl-windows.bat' en volg de installatie.
Je kunt C:\Files\texlive\2018 kiezen als installatiemap.

Na deze (lange) installatie moeten we het windows PATH aanpassen voor onze gebruiker zodat andere applicatie LaTeX kunnen vinden.

Zoek op 'environment' via het startmenu en klik op 'Edit environment variables for your account.'

![Klik op edit environment variables for your account](edit_environment.PNG)

Dubbelklik nu op Path in het bovenste venster.
Voeg het latex installatiepad toe aan de lijst Dus in ons geval 'C:\Files\TexLive\2018\bin\win32'

![Voorbeeld paden](paths.PNG)

Nu is de installatie klaar.

#### Texstudio installeren
Download de portable versie van [deze link](https://texstudio.org/#download).
Pak dit zip bestand uit onder de C:\Files map.

Dubbelklik op texstudio.exe binnen de nieuwe map om te kijken of het werkt.

Als er later wordt gevraagd met welk programma je een .tex bestand wilt openen, dan kun je hierbij jouw texstudio kiezen.

N.B. Met de portable versie krijg je niet een 'open with texstudio' zoals in de plaatjes hieronder. 
Je zult zelf eenmalig de koppeling moeten maken tussen tex files en texstudio.

#### GIT installeren

Download de portable versie van gitscm [hier](https://git-scm.com/download/win)
Pak deze uit binnen C:\Files

Voeg nu het pad toe naar "C:\Files\PortableGit\bin" op zelfde manier als bij TexLive.

Je kunt nu via Liquit ook sourcetree installeren en de rest van de handleiding volgen.



### Installatie op een desktop (met admin rechten)
Download en installeer de volgende programma's:

- [http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe](http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe)
- [https://www.sourcetreeapp.com/](https://www.sourcetreeapp.com/)
- [https://texstudio.org/](https://texstudio.org/)
- [http://gnuwin32.sourceforge.net/downlinks/coreutils.php](http://gnuwin32.sourceforge.net/downlinks/coreutils.php)
- [http://gnuwin32.sourceforge.net/downlinks/make.php](http://gnuwin32.sourceforge.net/downlinks/make.php)

Installeer alle programma's in hun default directories.

## Git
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