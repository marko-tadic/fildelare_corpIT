# Reflektioner 

## Utmaningar, felsökning och lärdomar
VS Code körde initialt terminalen i Windows (Git Bash) där Ansible inte var installerat. Löste detta genom att ansluta VS code direkt till Ubuntu via WSL-tillägget.
När Ansible skulle ansluta till Vagrant-maskinerna nekades inloggningen dels på grund av fel sökväg till .vagrant-mappen, och dels för att Windows-filsystemet ger filrättigheter 777 som SSH av säkerhetsskäl blockerar. Kopierade nycklarna till ~/.ssh/ i Ubuntu och satte chmod 600 för att lösa det.
Jag fick syntaxfel på grund av indenteringarna i YAML, så korrigerade det och lärde mig om shift + tab för att backa flera rader samtidigt. 
Eftersom jag har två klienter och ville ha en smidigare lösning än att lägga till varje klient manuellt så tog jag hjälp av LLM som föreslog att loopa direkt över inventory-gruppen med (`groups['nfs_client']`), vilket också gör koden mer dynamisk skulle jag behöva lägga till fler klienter i framtiden.
Det var mycket förvirrande att byta mellan VirtualBox och Vagrant i Windows och Ansible i WSL/Ubuntu, men kan vara på grund av att det är mycket nytt att lära sig och hålla reda på (VScode, Vagrant, flera terminaler, WSL) 
