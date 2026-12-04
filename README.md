<!-- This file is published as the README of the public releases repository at every release. The screenshots it
     shows live in that repository's screenshots/ folder and are copies of the app's own guide figures (plus the
     app icon); when a screen changes, copy the new figure there by hand. -->
<img src="screenshots/logo.png" width="80" alt="The pistudio logo: a π on a violet tile with an orange playhead">

# pistudio

pistudio records a music cover one part at a time, syncs the takes by their sound, composes a multicam video and
exports it for Reels, Shorts, TikTok and YouTube. It runs on your own computer, on Windows and, in a first build, on
a Mac. There is no account and nothing is hosted: your recordings stay on your disk, and the only thing the app asks
the network for is its own update.

This repository holds the installers and this page; the source is kept elsewhere.

![Compose: a 9:16 reel on the stage, the cameras panel, the layout picker and the multicam timeline](screenshots/compose.avif)

## What it does

A song in pistudio is one place for everything: the parts you record or import, their sync, the cut and the exported
videos.

![The Songs page: each song's cover, its parts and where it stands](screenshots/songs.avif)

### Record, one part at a time

Plug in your audio interface and pistudio records its inputs at once, each into its own track: sing into one
microphone while the guitar comes in on another input, and each recording becomes its own take. The takes you
already kept, a click track and a count-in in beats play in your headphones, with a countdown to get in place and a
lyrics panel that scrolls the words while you sing. The app measures your interface's latency with three test
pulses, so new takes land where you played them.

![Record: the interface's inputs on the left, the live camera stage, a paired phone's card on the right](screenshots/record.avif)

### Your phone is the camera

Scan a QR code and the phone's browser becomes a camera: nothing to install on the phone. It shows a live preview
on the Record page, films beside the computer at the size and rate you pick (up to 4K, HEVC where the phone offers
it, the lens of your choice) and sends the clip over Wi-Fi or a USB cable. The clip stays on the phone until the
computer confirms it holds the same file, byte for byte, so a dropped connection or a closed page loses nothing.
Several phones can film one take for a multicam cover. Native Android and iPhone camera apps exist as well; they
are not published here yet.

<img src="screenshots/phone-page.avif" alt="The phone page: connected, live on the computer, with the camera and link controls" width="300">

### Sync takes care of itself

Every take is lined up to the song by the sound it shares with the anchor, usually your finished mix or your first
take. The Sync page says how sure each alignment is, measures a camera's clock drift and corrects it, and the beat
grid is found for you, filling in the BPM. A take with nothing to correlate lines up by claps, by start marks or by
hand, and a lip-sync check compares picture and sound frame by frame.

![Sync: every take lined up to the master, with its confidence and offset](screenshots/sync.avif)

### An auto-director proposes the cut

The director listens to who plays, bar by bar, and proposes the cut: the camera that carries the part, two cameras
side by side when two play together, and no shot shorter than you allow. The whole proposal shows on the timeline
before anything changes; apply it in one step, keep the shots you made by hand, and undo it like anything else.

![The auto-director's proposal on the timeline: ghost shots over the current cut](screenshots/compose-proposal.avif)

Then make the cut yours: press a camera's number while the song plays to cut live, choose layouts (full frame, side
by side, stacked, a grid, picture in picture and more), punch in with animated zooms, add titles, time the lyrics as
captions, and give a shot a different take of the same part. Each track's sound has a cleaning chain — noise
removal, a compressor, a loudness target — and a hook finder marks the strongest bars of the song, ready to become
a Reel.

### Fix a take without recording it again

Edit take trims a take, or suggests the trim itself; frames the picture with zoom, quarter turns and mirror, with
9:16, 1:1 and 16:9 guides; picks the poster frame; hides stretches from the auto-director; splits a recording that
holds two run-throughs into two takes; keeps your notes on the take; and exports the take alone. Nothing is cut on
disk, and every edit can be undone.

![Edit take: the framing rectangle over the picture, and the strip of frames with the trim](screenshots/edit-take.avif)

### Export for every platform

Presets for YouTube (1080p and 4K), Instagram Reels, YouTube Shorts, TikTok, square and portrait: the right size,
frame rate and loudness, encoded on the graphics card where there is one, with a quick draft to check the cut
first. Chapters and a description are drafted for you, subtitles export as SRT, and the whole timeline exports to
DaVinci Resolve or Final Cut Pro if you want to finish there.

<img src="screenshots/compose-export.avif" alt="The Output tab: the Instagram Reels preset and a finished draft render" width="380">

### And throughout

- Every change lands in the song's history: undo on every page, named versions, and two versions compared side by
  side.
- A song backs up to a folder or a .zip and restores anywhere; beside its files it is a plain `song.json`.
- The app speaks English, Brazilian Portuguese and Spanish, with an illustrated guide inside (**How to use**).
- Everything works with the mouse, and everything has a key; the keys can be changed in Settings.

## Install

1. Open [the latest release](../../releases/latest) and download `pistudio-Setup-X.Y.Z.exe`.
2. Run it. Windows says **Windows protected your PC**, because the installer is not signed with a publisher's
   certificate yet: choose **More info**, then **Run anyway**. If **Smart App Control** is on, Windows blocks
   unsigned apps and offers no way past it.
3. Say who it is for. **Only for me** installs into your own programs folder, asks for no administrator rights and
   lets updates install by themselves. **Anyone who uses this computer** installs into `C:\Program Files\pistudio`:
   Windows asks for permission then, and again at every update.
4. Keep the folder it offers or choose another. For a folder it may not write to, Setup keeps **Install** off and
   says why.

pistudio needs 64-bit Windows 10 or 11, and ffmpeg with ffprobe, version 8 or later, which it does not bring with it.
One way to get them is `winget install Gyan.FFmpeg` in a terminal; pistudio finds them by itself, or you point it to
them in **Settings**, under **Media toolchain**.

## Install on a Mac

The Mac build is new and has fewer comforts than the Windows one: it is not signed with an Apple developer
certificate, it does not update itself, and its keys are on Control rather than Command.

1. Open [the latest release](../../releases/latest) and download `pistudio-X.Y.Z-arm64.dmg` for a Mac with Apple
   silicon (M1 or later), or `pistudio-X.Y.Z-x64.dmg` for a Mac with an Intel processor.
2. Open it and drag pistudio into **Applications**.
3. Open pistudio. macOS refuses the first time, because it cannot check who made the app. Open **System
   Settings**, **Privacy & Security**, scroll to the line about pistudio and choose **Open Anyway**.
4. macOS asks before pistudio uses the camera, the microphone and your Documents folder, where it keeps your songs.
   It asks again after each new version, because every build is signed anew.

pistudio needs macOS 12 or later and ffmpeg 8 or later. One way to get ffmpeg is `brew install ffmpeg` with
[Homebrew](https://brew.sh); pistudio finds it there by itself.

To update on a Mac, download the newer `.dmg`, quit pistudio and drag the new app over the old one. Your songs (in
`Documents/pistudio/library` unless you chose another folder) and the app's data
(`~/Library/Application Support/pistudio`) are left alone.

## Check your download

Each release lists the SHA-256 checksum of its files in `SHA256SUMS.txt`. In PowerShell:

```
Get-FileHash .\pistudio-Setup-X.Y.Z.exe -Algorithm SHA256
```

The line it prints must match the installer's line in that file. On a Mac, in Terminal:

```
shasum -a 256 ~/Downloads/pistudio-X.Y.Z-arm64.dmg
```

## Update

On Windows, pistudio updates itself. Now and then it looks in this repository for a newer version, downloads it in the
background and installs it when you close the app; **Restart to update**, in **Settings** under **App**, installs
it at once and opens pistudio again. Nothing starts while you record, and nothing is sent but the request for the
update. Turn **Update automatically** off there and pistudio asks for nothing by itself: **Check for updates** then
looks when you click it, and **Download** fetches what it found. **What’s new** lists the changes in the version
you are running.

An update is not signed by a publisher either. The app checks each download against the checksum this repository
publishes with it.

To update by hand, download the newer installer and run it: it installs over the older one. Close pistudio first;
the installer waits for it and never closes it for you, so a take or a render is not cut short.

Your songs (in `Documents\pistudio\library`, or in `Documents\Covers\library` if they were already there, unless you
chose another folder) and the app's own data are left alone.
Do not keep songs inside the folder pistudio is installed in: every update replaces that folder, and the app refuses
to use it as its library.

Only install a newer version over an older one. An older pistudio does not open data a newer one has used, and says
so when it starts.

## Uninstall

In Windows, **Settings**, **Apps**, **Installed apps**: find pistudio and choose **Uninstall**. That removes the
program, its shortcuts and its entry in that list. Your songs and the app's data (`%APPDATA%\pistudio`: its
database, settings and logs) stay where they are, so a later install finds them again. For nothing to be left,
delete your library folder and `%APPDATA%\pistudio` by hand afterwards.

## Em português

O pistudio grava um cover uma parte de cada vez com a sua interface de áudio, usa o celular como câmera (basta ler
um código QR na página Gravar), sincroniza as gravações pelo som que elas compartilham, propõe os cortes com um
diretor automático e exporta para Reels, Shorts, TikTok e YouTube — tudo no seu computador, sem conta e sem nuvem.
O app fala português do Brasil, com um guia ilustrado dentro dele. Baixe `pistudio-Setup-X.Y.Z.exe` na
[versão mais recente](../../releases/latest) e execute. O
Windows avisa que protegeu o computador, porque o instalador ainda não é assinado: escolha **Mais informações** e
depois **Executar assim mesmo**. A instalação pergunta se é só para você (sem direitos de administrador) ou para
todos que usam o computador (em Arquivos de Programas, com a permissão do Windows). O pistudio precisa do ffmpeg 8
ou mais novo instalado. O pistudio se atualiza
sozinho: procura uma atualização de tempos em tempos, baixa em segundo plano e instala quando você fecha o app; em
**Configurações**, em **App**, **Atualizar automaticamente** desliga isso. Para atualizar à mão, feche o pistudio e
execute o instalador mais novo por cima. Suas músicas e os dados do app ficam como estão.

No Mac, baixe `pistudio-X.Y.Z-arm64.dmg` (Apple silicon) ou `pistudio-X.Y.Z-x64.dmg` (Intel) e arraste o pistudio
para **Aplicativos**. Na primeira vez o macOS se recusa a abrir, porque o app ainda não é assinado: em **Ajustes do
Sistema**, **Privacidade e Segurança**, escolha **Abrir Mesmo Assim**. No Mac o pistudio ainda não se atualiza
sozinho: baixe o `.dmg` mais novo e substitua o app. O ffmpeg vem do Homebrew (`brew install ffmpeg`).

## En español

pistudio graba un cover parte por parte con tu interfaz de audio, usa el teléfono como cámara (basta leer un código
QR en la página Grabar), sincroniza las tomas por el sonido que comparten, propone los cortes con un director
automático y exporta para Reels, Shorts, TikTok y YouTube — todo en tu equipo, sin cuenta y sin nube. La aplicación
habla español, con una guía ilustrada dentro. Descarga `pistudio-Setup-X.Y.Z.exe` de la
[versión más reciente](../../releases/latest) y
ejecútalo. Windows avisa de que protegió el equipo, porque el instalador todavía no está firmado: elige **Más
información** y después **Ejecutar de todas formas**. La instalación pregunta si es solo para ti (sin derechos de
administrador) o para cualquiera que use el equipo (en Archivos de programa, con el permiso de Windows). pistudio
necesita ffmpeg 8 o posterior instalado. pistudio
se actualiza solo: busca una actualización cada cierto tiempo, la descarga en segundo plano y la instala al cerrar
la aplicación; en **Configuración**, en **Aplicación**, **Actualizar automáticamente** lo desactiva. Para
actualizar a mano, cierra pistudio y ejecuta el instalador más nuevo encima. Tus canciones y los datos de la
aplicación se quedan como están.

En un Mac, descarga `pistudio-X.Y.Z-arm64.dmg` (Apple silicon) o `pistudio-X.Y.Z-x64.dmg` (Intel) y arrastra
pistudio a **Aplicaciones**. La primera vez macOS se niega a abrirla, porque la aplicación todavía no está
firmada: en **Ajustes del Sistema**, **Privacidad y seguridad**, elige **Abrir igualmente**. En el Mac pistudio
todavía no se actualiza solo: descarga el `.dmg` más nuevo y sustituye la aplicación. ffmpeg se instala con
Homebrew (`brew install ffmpeg`).
