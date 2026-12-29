---
title: 隱私政策 · Privacy Policy
permalink: /privacy/
---

# 極光圍棋隱私政策

生效日：2026-12-28

**極光圍棋不收集任何資料。** 沒有帳號、沒有伺服器；app 只連到 Apple：App Store、Apple 代管的語音資料，與 Game Center，不連到任何我們的伺服器。

## 存在你裝置上的東西

app 把下面這些檔案寫在它自己的資料夾（Application Support/AuroraGo）裡，只有這台裝置與它的系統備份
（iCloud 備份或電腦備份）會有它們，只有合作模式的棋譜與分析，隊友的裝置也各存一份；我們都讀不到：

- 級位進度（`progress.json`）、外觀設定（`appearance.json`）與各種聲音的音量（`sound.json`）；
  和好友下過合作模式，級位進度裡還有隊友的 Game Center 玩家代碼，重新連上那一盤時用，開下一盤就清掉；
- 證書（`certificates.json`）：每張證書發出的日子、你寫在證書上的名字，與這台裝置上次登入的 Game Center 玩家代碼（重設證書時用來清除那位玩家的成就）；
- 每一盤的棋譜與引擎分析（`record.json`、`record.sgf`、`analysis.json`）；合作模式的棋譜還有全隊每個人的 Game Center 暱稱與級位，包括你的；
- 開場影片是否看過（`film.json`）與神經網路是否載入成功（`networks.json`），各附 app 的安裝位置與系統版本；
- 診斷記錄（`engine.log`）：執行時間、記憶體與溫度，你點了什麼，對局的著手、解說的文字與取得的證書，以及合作模式的連線情形（含隊友的 Game Center 玩家代碼）。這個檔不進系統備份，太大時刪掉最舊的部分。

小工具要用的檔案另外存在 app 與它的小工具共用的資料夾（App Group），同樣只在這台裝置與它的系統備份裡，我們讀不到：

- 畫好的圖：對局、最大失著與證書（證書上有你寫的名字），連同每張圖的底色、給「旁白」讀的文字和它的語言，與點下去要打開的地方；
- app 目前的主題、app 的語言，與已發出的證書是哪幾張；
- 你放的小工具的內容、主題與尺寸，系統給各尺寸的實際大小，與系統上次要它的圖的時間。

鏡這個主題會讀裝置的傾斜角度，讓背景跟著動；app 不儲存也不傳送它。

刪除 app 就刪除以上全部；備份裡的副本依備份自己的規則保留與刪除，隊友裝置上的合作模式棋譜與分析不會跟著刪除。

## App 內購買

自選級位是一次買斷的 App 內購買。付款、收據、退款與家人共享全由 Apple 的 App Store 處理，app 只向 App Store
查詢「這個 Apple 帳號是否已購買」。Apple 對這些資料的處理依 Apple 的隱私權政策：https://www.apple.com/legal/privacy/。

## 語音資料

自動解說的語音，中文與英文各有一種；不論哪一種，解說的文字都不會為此送出裝置：

- 中文的語音在你的裝置上合成，合成要用的語音資料要下載；裝置不能合成語音時，app 不下載它，解說只有文字；
- 英文的語音是事先產生好的聲音檔，要下載，app 只在你的裝置上播放它們。

語音資料由 Apple 代管。「語音」音量不是 0 時，app 從 Apple 下載目前使用的語言的那一種；換了語言，才下載另一種，已經下載的那一種留在裝置上。

## Game Center

你若在裝置上登入了 Game Center，app 會把取得的證書回報為 Game Center 成就，也讀回你在極光圍棋已有的成就來找回證書，並在第一次詢問證書名字時預先填入你的 Game Center
暱稱——寫不寫、寫什麼由你決定，存在上面的 `certificates.json`。成就由 Apple 的 Game Center 處理，依 Apple 的隱私權政策：
https://www.apple.com/legal/privacy/。我們讀不到它們。不登入也照樣取得證書與寫上名字。

合作模式是你和 Game Center 好友同隊對電腦下一盤。這一盤的著手、還沒落下的幽靈棋子、你的 Game Center 暱稱與級位、
這一盤的分析，經 Apple 的 Game Center 在你和隊友的裝置之間傳送，棋譜（含每個人的暱稱與級位）與分析會存在每個人的裝置上；不經我們的伺服器（我們沒有伺服器），我們讀不到。
邀請誰由你在 Game Center 的邀請畫面上選；隊友不在場、重新邀請時，app 可能從 Game Center 的最近玩家裡找出那位隊友；app 不讀你的好友名單。

## 沒有的東西

沒有分析工具、沒有廣告、沒有追蹤、沒有第三方 SDK。app 不以兒童為對象，也不向任何人收集資料。

## 變更與聯絡

政策若有變更，會更新這一頁與生效日。問題請寄 bolster_rotary_0x@icloud.com。

---

<div lang="en" markdown="1">

# Aurora Go Privacy Policy

Effective: 2026-12-28

**Aurora Go collects no data.** There is no account and no server; the app goes online only to Apple — the App Store,
the voice data Apple hosts, and Game Center — never to a server of ours.

## What stays on your device

The app writes these files in its own folder (Application Support/AuroraGo). Only this device and
its system backups (iCloud Backup or a computer backup) have them, except that a co-op game's record and analysis are
also kept on each teammate's device; we cannot read any of it:

- your ladder progress (`progress.json`), appearance settings (`appearance.json`) and sound levels (`sound.json`);
  after a co-op game with friends, the progress also holds your teammates' Game Center player identifiers, for rejoining
  that game, until your next game begins;
- your certificates (`certificates.json`): the day each was issued, the name you wrote on them, and the
  Game Center player identifier last signed in on the device (a certificate reset clears that player's
  achievements);
- each game's record and engine analysis (`record.json`, `record.sgf`, `analysis.json`); a co-op game's record also
  holds the Game Center nickname and rung of everyone on the team, yours included;
- whether the opening film has been seen (`film.json`) and whether the neural networks loaded (`networks.json`), each
  with where the app is installed and the system's version;
- a diagnostic log (`engine.log`): timings, memory and thermal state, what you tapped, the games' moves, the explanation
  text and the certificates earned, and how a co-op game's connection went (with your teammates' Game Center player
  identifiers). This file is left out of system backups, and its oldest part is deleted when it grows too large.

The files its widgets need are kept apart, in the folder the app shares with them (its App Group), likewise only
on this device and in its system backups; we cannot read them:

- the drawn pictures: the game, the largest mistake and the certificates (a certificate bears the name you wrote),
  with each picture's ground colour, the words VoiceOver reads for it, the language they are written in, and what a
  tap on it opens;
- the app's current theme, the app's language, and which certificates have been issued;
- the content, theme and size of each widget you placed, the dimensions the system gives each size, and when the
  system last asked for its picture.

The <span lang="zh-Hant">鏡</span> (Mirror) theme reads how the device is tilted, to move its background; the app neither stores nor sends it.

Deleting the app deletes all of it; copies in a backup follow the backup's own rules, and the co-op games' records and
analysis on your teammates' devices are not deleted with it.

## In-app purchase

Rung choice (<span lang="zh-Hant">自選級位</span>) is a one-time in-app purchase. Payment, receipts, refunds and Family Sharing are
handled entirely by Apple's App Store; the app only asks the App Store whether this Apple Account owns
the purchase. Apple's handling of that data is governed by Apple's privacy policy:
https://www.apple.com/legal/privacy/.

## Voice data

The auto-explanation has one voice for Chinese and one for English; with either, the explanation text is not sent off
your device for it:

- the Chinese voice is synthesised on your device, from voice data that is downloaded; where the device cannot
  synthesise it, the app does not download the data and the explanation is in writing only;
- the English voice is sound files made in advance, which are downloaded; the app only plays them on your device.

The voice data is hosted by Apple. While the Voice level is above 0, the app downloads from Apple the voice of the
language in use; the other is downloaded only once you change the language, and the one already downloaded stays on the
device.

## Game Center {#game-center-1}

If you are signed in to Game Center on the device, the app reports the certificates you earn as Game Center
achievements, reads back the achievements you already have in Aurora Go to restore your certificates, and fills in your
Game Center nickname the first time it asks for the name to write on your certificates — whether and what to write is
yours, kept in `certificates.json` above. Achievements are handled by Apple's Game Center under Apple's privacy policy:
https://www.apple.com/legal/privacy/. We cannot read them. Without Game Center you earn the certificates and write your
name all the same.

Co-op mode (<span lang="zh-Hant">合作模式</span>) is one game against the computer, played as a team with your Game Center friends. The
game's moves, the ghost stones not yet played, your Game Center nickname and rung, and the game's analysis pass
between your device and your teammates' through Apple's Game Center — not through a server of ours (we have none) —
and we cannot read them. The record (with everyone's nickname and rung) and the analysis are kept on each player's
device. Whom to invite is yours to pick on Game Center's own invitation sheet; when a teammate who is away is invited
again, the app may look them up among Game Center's recent players. The app does not read your friends list.

## What there is none of

No analytics, no advertising, no tracking, no third-party SDKs. The app is not directed at children,
and it collects data from no one.

## Changes and contact

If this policy changes, this page and its effective date are updated. Questions:
bolster_rotary_0x@icloud.com.

</div>
