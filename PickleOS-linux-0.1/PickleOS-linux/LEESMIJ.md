# Pickle OS (Linux) \U0001F952

Een eigen Linux-distributie in Pickle-stijl, gebouwd met Debian live-build.
Deze versie: **0.1**.

## Wat zit erin (v0.1)
- Pickle-opstartscherm (Plymouth): het logo op donkergroen
- Pickle-achtergrond met het augurkenpatroon, op het bureaublad en het inlogscherm
- XFCE-bureaublad in een donker thema
- Het `pickle`-commando in de terminal (`pickle --versie`, `pickle --vandaag`, `pickle update`)
- De Doto-letter staat klaar voor later gebruik
- **Pickle Winkel**: apps downloaden via Flathub (Spotify, Discord, Blender, Kdenlive...)
- Firefox, bestandsbeheer, teksteditor, foto's en meer

## Hoe wordt het gebouwd
GitHub Actions bouwt bij elke wijziging een **ISO-bestand** (tabblad **Actions**).
Dat bestand zet je op een USB-stick, of je test het in VirtualBox.

Let op: het bouwen duurt **20 tot 45 minuten** en downloadt veel. Dat hoort zo.

## Zelf testen
- **Veilig in een virtuele machine:** open de ISO in VirtualBox (Nieuw -> type Linux/Debian 64-bit -> bij opstarten de ISO kiezen).
- **Op een echte computer:** schrijf de ISO met Balena Etcher naar een USB-stick en start daarvan op. Je kunt Pickle OS eerst **uitproberen** zonder iets te installeren.

## De versie veranderen
Het versienummer staat op twee plekken: boven in `auto/config` (`--iso-volume`) en in
`config/includes.chroot/usr/local/bin/pickle` (`VERSIE=`). En in de ISO-naam in `.github/workflows/build.yml`.

## Wat komt er nog (volgende stappen)
- Pickle-startmenu met tegels en sneltoetsen (zoals op de telefoon)
- Eigen Pickle Winkel in plaats van de standaard app-winkel
- Wifi-scan, AI-sandbox en Pickle Lab als echte apps
- Een eigen Pickle-kleurenthema voor alle vensters

## Licenties
Doto-lettertype: SIL Open Font License (zie `licenses/`).
Gebouwd op Debian; alle onderdelen zijn vrije software.
