- Q: What is AAEmu?
- A: It's an open source server side emulator code to communicate with the ArcheAge 3.0.3.0 Client.
***
- Q: What can I do to help?
- A: If you're fluent in C#, contact @Broc and he can give you a basic rundown of how things work and get you started.
- A2: If you're just looking to help test we still need you! Just download the client & launcher found on the wiki and report bugs in #bug-report after becoming a Tester role using #role-request .
***
- Q: My client crashes.
- A: Delete the ArcheAge folder entirely from your documents directory with the client closed, if it continues to crash please provide details including the crash log.
***
- Q: Where can I find the wiki?
- A: https://github.com/NL0bP/AAEmu/wiki
***
- Q: How do I make my own server?
- A: For local hosting of your own server, the guide can be found on the wiki. If you have any issues, please provide a detailed description and screenshots. We will improve the guide in future.
***
- Q: What client should I use to play/test?
- A: The wiki provides all of the files you need, but we personally recommend https://mega.nz/folder/C3Q0WQjT#vRUethZLPiYSo2B4nE_etg/file/urYCTQ4a
***
- Q: Where can I find the launcher?
- A: https://github.com/ZeromusXYZ/AAEmu-Launcher/releases
***
- Q: How do I use the launcher?
- A: https://github.com/ZeromusXYZ/AAEmu-Launcher/wiki
***
- Q: How do I use commands in game to spawn things in/fly/teleport?
- A: Type /help in local chat. It'll bring up a list of commands and you can work from that.
***
- Q: My client is crashing after I changed my game to DirectX 9 (it worked the first time I started but doesn't anymore)?
- A: This is related to having played newer versions of ArcheAge and something conflicting when trying to launch the 1.2 version. Change your DX version back to 11 OR use Zero's newest launcher to generate a new config file automatically as seen here
![](https://media.discordapp.net/attachments/537668021871837185/582318711579344902/unknown.png)
***
- Q: Where can I find IDs for NPC/Mobs/Items/etc?
- A: http://archeagedatabase.net/ or by opening the included database file in your client.
***
- Q: I'm getting loot related tables missing from my server database, how do I get these?
- A: Replace your server database with this file, NOT the one from your client https://drive.google.com/file/d/1OQv_1QrkBJ02ttC4Vqj20p7C2uD57DCl/view?usp=sharing
***
- Q: When making my own server during step #5 on the wiki what does the Insert SQL statement set as the password?
- A: "n4bQgYhMfWWaL+qgxVrQFaO/TxsrC4Is0V1sFbDwCgg=" is actually "test" that is encrypted.
***
- Q: If I want to make my own password, can I use normal text like "password123" in the database?
- A: No, you need to encrypt it using a base64 SHA256 hash.
***
- Q: What's the code for encrypting the password?
- A: In javascript for example you can do something like

`const crypto = require('crypto');`

`const hash = crypto.createHash('sha256').update('MYPASSWORDHERE').digest('base64');`

`console.log(hash);`
***
- Q: What is the maximum grade for items when spawning them?
- A: Mythic
***
- Q: I need a specific client where can I find a directory of all clients?
- A: https://mega.nz/#F!C3Q0WQjT!vRUethZLPiYSo2B4nE_etg
***
- Q: Do you have a already pre-compiled version of the dev branch as of 04/01/2024?
- A: This includes batch scripts to start the files as well, but you still need to follow the wiki in regards to setup (except the latest SQL file is included in your server source already so do not replace the server side one). This just gives you access to the latest source code for version 3.0.3.0 without needing visual studio (although the source code is included). https://github.com/NL0bP/AAEmu/releases
***