<p align="center"><img src="images/logo.svg" width="96" alt=""></p>

<h1 align="center">MaxDeck</h1>

<p align="center">
A mixer, soundboard and voice effects for Windows, with virtual sound cards of its own.<br>
An old Android phone can be its control surface.
</p>

<p align="center">
<b>The download of version 1.01 will be here soon.</b><br>
Freeware · Windows 10 and 11 · English and Greek
</p>

![The mixer, with nine channels, voice effects and the soundboard](images/mixer.png)

MaxDeck gives you what a streaming mixer on your desk gives you, without the hardware. Games, voice chat, music and the browser each get their own sound card in Windows. You set how loud you hear each one, and separately how loud your stream hears it.

## What it does

### Mixer
- **Five virtual outputs:** System, Game, Chat, Music and Browser.
- **Two virtual microphones:** *Chat Mic* for Discord, Teams or your game, and *Stream Mix* for OBS.
- **Two volumes per channel:** one for you and one for the stream. They move together until you separate them.
- **Programs go where you want:** click a channel and choose its programs. MaxDeck sends them there every time.
- **Real level meters** and mute on every channel.

![Choosing which programs play on the Game channel](images/programs.png)

### Routing
One table shows who hears what: you, your stream, your friends, or the recording for the pads.

![The routing table](images/routing.png)

### Voice
- Noise gate, 5-band equalizer, compressor and de-esser.
- Four ready settings: Natural, Warm, Clear and Headset.
- Six effects you can change: Hall, Echo, Deep, High, Robot and Megaphone.
- *Cough* mutes your voice while you hold it, and *Bleep* covers it with a tone.

![The voice page, with equalizer, compressor and effects](images/voice.png)

### Soundboard
- Banks of 12 pads, for WAV, MP3, FLAC, M4A and other files.
- **Keep the last 5, 15, 30 or 60 seconds** of what you just heard, on a pad, with one key.
- Hold an empty pad to record.
- Trim on the waveform, set the volume, loop, and give it a name.
- Your friends and your stream hear the pads together with your voice.

![Trimming a sound on its waveform](images/pad.png)

### Made to be fast
- Every page and pad has a key, and mutes, pads, effects and profiles can also have a shortcut that works in all of Windows.
- Profiles keep volumes, routing and effects for each occasion. You can export and import them.
- Five skins: MaxDeck, Arcade, Synthwave, Inferno and Wasteland. You can copy one and make your own.

![Four of the skins](images/skins.png)

### Your phone as a control surface
Faders, mutes, pads, effects and profiles, on any phone or tablet with Android 7 or later. It connects with a USB cable or over Wi-Fi. The phone is optional.

![The phone app: mixer, stream volumes and pads](images/phone.png)

## Install MaxDeck

1. Download the setup (soon) and save your open work.
2. Open it. The setup has no paid certificate yet, so Windows may say "Windows protected your PC". Choose **More info**, then **Run anyway**.
3. Leave the virtual sound cards ticked. USB devices may disconnect for a moment while their driver is installed.
4. Start MaxDeck and choose your headphones and your microphone.
5. In Discord, choose **MaxDeck Chat Mic** as the input device. In OBS, add **MaxDeck Stream Mix** as an audio input.

The virtual devices work while MaxDeck is open. You can minimise it.

**You need** Windows 10 version 21H2 or later, or Windows 11, on a 64-bit Intel or AMD computer.

## Install the app on your phone

The phone app is not on Google Play for now. It comes with MaxDeck, so there is nothing else to download. Open the **Phone** page in MaxDeck and choose one of two ways.

![The Phone page in MaxDeck](images/phone-page.png)

### Over Wi-Fi

1. Connect the phone to the same network as the computer.
2. In MaxDeck, click **Show the code**. If Windows asks about the firewall, allow MaxDeck in private networks.
3. Scan the code with the **camera of the phone** and open the page.
4. Tap **Download for Android** and open the file.
5. Android asks whether the browser may install apps. Tap **Settings**, allow it, go back and tap **Install**. If Play Protect does not know the app, choose **More details**, then **Install anyway**.
6. Open MaxDeck on the phone, tap **Scan the code** and scan the same code again.

You can then take the permission away from the browser again.

### With a USB cable

1. On the phone, open **Settings → About phone** and tap **Build number** seven times. On Xiaomi phones, tap the **OS version** or **MIUI version** instead.
2. Open **Developer options** and switch on **USB debugging**. On Xiaomi phones, switch on **Install via USB** too.
3. Connect the cable, and allow this computer on the phone.
4. In MaxDeck, click **Connect** next to the phone. MaxDeck installs the app and connects it. No code is needed.

If the phone does not appear, try another cable, because some only charge, or install the USB driver of its manufacturer.

### Updates of the phone app
With a cable, MaxDeck updates the app when it connects. Over Wi-Fi, repeat the steps above, and the new version replaces the old one.

## The audio driver

MaxDeck does not have a kernel driver of its own. Its sound cards are virtual USB devices, connected to Windows by **[usbip-win2](https://github.com/vadimgrn/usbip-win2)**, a signed open source driver created by **[Vadym Hrynchyshyn (vadimgrn)](https://github.com/vadimgrn)** under the BSD 2-Clause licence. The setup contains the original, unchanged installer of version 0.9.8.1. Many thanks to its creator, without whom MaxDeck would not have its sound cards.

Please know before you install it:
- It is a kernel driver. It can, rarely, crash Windows.
- MaxDeck limits who may use the driver, so that ordinary programs cannot connect devices through it.
- It has not been tested with anti-cheat software such as Riot Vanguard.
- You can remove it at any time in MaxDeck, on the **Devices** page, or together with MaxDeck.

Without the driver, MaxDeck has no virtual sound cards.

## Privacy

No account, no ads and no telemetry. MaxDeck does not connect to the internet. It talks only to phones that you connect yourself. The connection to a phone is encrypted.

## Licence

MaxDeck is freeware. You may use it free of charge, also for streams and videos that you earn money with, and share the unchanged setup. See [LICENSE.txt](LICENSE.txt). The source code is not published.

Software of others in MaxDeck keeps its own licences, which are listed in `LICENSES.txt` in the program's folder. The interface is made with [Slint](https://slint.dev).

MaxDeck is not connected with the makers of the programs and devices named here.

## Problems and ideas

Please open an [issue](https://github.com/maxilosgr/maxdeck/issues). Say which version of Windows and of MaxDeck you have, and what you did just before.
