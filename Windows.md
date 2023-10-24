Windows Updates

Ik heb dat probleem dat die twee  DC’s geen updates op willen halen ook opgelost. Kwestie van 3 commando’s (als admin)

netsh winhttp reset proxy
net stop wuauserv
net start wuauserv
Check voor windows updates:

·         wuauclt.exe /checknow

Rapporteer updates naar de geconfigureerde updateserver:

·         wuauclt.exe /reportnow

GPO

Op de client

Check de resluterende GPO’s:

·         .\gpresult.exe /r