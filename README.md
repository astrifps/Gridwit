# Gridwit

A quiz board game for game night with friends. One person hosts, everyone else buzzes in from their own PC.

## Features

- Two boards, with bigger values on the second
- A **Golden Gamble** wager question on each board
- Reading timer that adjusts to the length of each question
- Buzzers, player symbols, sound effects and answer reveals
- Built-in game maker, with games saved as files
- A separate screen to share, so the answers stay private
- Dev mode with three fake players

## Download

1. Go to [Releases](https://github.com/astrifps/Gridwit/releases/latest).
2. Download `Gridwit-Windows.zip`.
3. Right-click it and choose **Extract All**.
4. Open **Gridwit.exe**.

Windows may show a warning because the app isn’t signed. Click **More info**, then **Run anyway** if you trust the person who sent you here.

You need Windows (64-bit) and an internet connection.

## Hosting a game

1. Click **Host a game** and share the room code with your friends.
2. Click **Open screen to share** and show only that window. Your host panel contains the answers.
3. Click **Load game file**, then **Start game** once everyone has joined.
4. Players call out a question and you click it.
5. Mark each answer **Correct** or **Wrong**.

## Joining a game

Enter the room code and your name, then click **Join**. When the question appears, hit **Buzz**.

## Making a game

Click **Make a game**, fill in both boards, then click **Save to file**. Keep game files private, because they contain the answers.

## Controls

| Key | Action |
| --- | --- |
| F11 | Full screen |
| Ctrl + mouse wheel | Zoom |
| Ctrl + 0 | Reset zoom |

## Updates

Small updates install automatically when you reopen the app. For bigger ones, the app offers a download button.

## Good to know

- The host’s app runs the game. Closing it ends the room.
- Players connect using PeerJS and WebRTC, so only share room codes with people you trust. Some school or work networks may block the connection.

## Credits

Built with [Electron](https://www.electronjs.org/) and [PeerJS](https://peerjs.com/).
