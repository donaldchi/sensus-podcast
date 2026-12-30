# Podcast for the Sensus

An unofficial app for Volvo Sensus head units (IHU 3.2) that finds podcasts and plays them, for installing with [Homebrew (SPAppstore)](https://github.com/aaayd/SPAppstore).
Not made or supported by Volvo Cars or by any publisher. Use it at your own risk. ([日本語](#日本語))

**0.2.0 has not been tried in a car yet**, only in an emulator on a PC, with real shows from the US, the UK, Germany, France and Sweden. Earlier versions, up to 0.1.3, run in one car (XC90 2022, IHU 3.2).

New in 0.2.0:
- The app is in English, or in Japanese: **Find → More…**
- Shows from 38 countries, with topics in 15 languages. Three countries stay on the page for a quick change
- Digits on the keyboard. Accents are not needed: "nyheter fran" finds "Nyheter från"
- Shows whose addresses are very long, such as the BBC's, play

## Installing
In Homebrew: **Repositories → Add repository**, and type `github.com/donaldchi/sensus-podcast/tree/main/car`. If the app was running during an update, the new version is there after a restart of the unit.

## What it does
- Finds shows by name, publisher or topic, in Apple's list of podcasts. Chinese can be typed in pinyin; Japanese and Korean have keys of their own
- Follows shows and says what is new; goes on where you stopped; -15 and +30 seconds, 0.8 to 2 times the speed, the next episode by itself, a sleep timer
- Goes on playing behind the home screen, and has its keys in the open tile
- Pauses when the radio or a call takes the sound. It does not start again by itself

## What it does not do yet
- **It plays MP3 only.** Shows in AAC can be opened, but not played
- Some publishers send their sound without encryption (http), which the car often refuses. The BBC's may be among them
- It does not know whether the car drives, so the page stays the same. Please look for shows and type only while parked

## What it sends and keeps
- What you look for goes to Apple (itunes.apple.com); shows, sound and pictures are asked for from their publishers. The beginning of an episode that you are likely to choose is loaded ahead, which a publisher may count as a play
- The shows you follow, where you stopped and what you looked for stay in the car. The log (`\HDD3\homebrew\logs\Podcast`) has no names, addresses or words that were looked for

## Licence
For noncommercial use only, as it uses code of SPAppstore: [LICENSE.md](LICENSE.md), [NOTICE.md](NOTICE.md).

## 日本語
Volvo の Sensus（IHU 3.2）でポッドキャストを探して聴く、非公式の個人制作アプリです。0.2.0 は実車では未確認です。

- 画面は英語と日本語を **Find → More…（探す → ほか…）** で切り替えられます。0.1.x から更新した場合は、日本語のままです
- 38か国の番組を探せます。よく使う3か国は「探す」の画面で切り替えられます
- 再生できるのは MP3 の番組だけです。番組探しや文字の入力は停車中に行ってください
