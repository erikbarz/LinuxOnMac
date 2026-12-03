# LinuxOnMac
how to install ubuntu to an intel based MacBook Air

## Distro Wahl
	• Ubuntu mit GNOME
	• Mint XFCE , falls Ubuntu zu langsam ist
	
 ## OS Update 
	sudo apt update && sudo apt upgrade -y

## WLAN Treiber nachinstallieren
	GUI Variante
	Für Broadcom-WLAN-Treiber (häufig bei MacBooks) öffne „Zusätzliche Treiber“ (Additional Drivers) und wähle den „broadcom-wl“ oder „bcmwl-kernel-source“
	 
	kommando
	sudo ubuntu-drivers autoinstall oder sudo apt install bcmwl-kernel-source
	
## Ubuntu Customizing
	### Erweiterte Settings ermöglichen
	sudo apt install gnome-tweaks gnome-shell-extensions
	
	### Theme  Installation: 
	git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git && cd WhiteSur-gtk-theme && ./install.sh 
	dann in GNOME Tweaks aktivieren.
	
	### Icons
	WhiteSur-icon-theme herunterladen
	Git clone https://github.com/vinceliuice/WhiteSur-icon-theme  && cd WhiteSur-gtk-theme && ./install.sh 
	Ggf. noch auswählen
	
	### Schriftart
	Inter Regular herunterladen https://fonts.google.com/specimen/Inter
	Entpacken nach ~/.fonts/
	In Tweaks: Interface Text auf Inter Regular 11
	
	### Custom Dock
	sudo apt install gnome-shell-extension-dashtodock
