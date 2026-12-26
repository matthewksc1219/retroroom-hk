# 舊時光遊戲室 RetroRoom HK

開枱即玩，回到舊時光。19 款香港懷舊遊戲免下載、免註冊，撳一下即開枱；大字大掣，長者同新手都玩得順。可加到手機主畫面，當 WebApp（PWA）全屏使用。

**免費、冇廣告、任何人可用。** 虛擬籌碼只供娛樂：冇現金價值，不可購買、兌換或提現，亦冇任何獎品；籌碼用完可免費重置。

## 功能

- **19 款遊戲全部即玩**（複雜遊戲為清楚標示的簡化規則版）
  - 牌局（8）：換牌十三張、十三張、一台牛、鋤大D、鬥地主、射龍門、排七、廿一點
  - 麻雀（3）：香港麻雀、跑馬仔麻雀、台灣麻雀
  - 經典（4）：牌九、魚蝦蟹、大話骰、圍枚
  - 懷舊棋類（4）：飛行棋、鬥獸棋、波子棋、天下太平
- 單機 AI 對手、提示掣、AI 難度（輕鬆／標準／高手）
- 搜尋、分類／難度下拉篩選、熱門／最近玩過／收藏
- 一般模式（大字大掣、少步驟）＋進階模式（提示＋統計）
- 繁體中文（香港用字）／简体中文／English 即時切換，並記住選擇
- 無障礙：字體大小、高對比、減少動畫、鍵盤操作、音效／震動可關
- 手機底部五分頁、入局全屏、暫停／返回／規則大掣；桌面側欄版面
- 收藏、戰績、虛擬籌碼同設定只存喺你部裝置（localStorage），唔會上傳
- PWA：首次開啟需要網絡，之後 19 款單機遊戲可離線玩；有新版本會溫和提示更新

## 加到主畫面（安裝 WebApp）

- **iPhone／iPad Safari**：撳「分享」→「加入主畫面」，之後撳圖示全屏開。
- **Android Chrome**：撳瀏覽器選單 →「安裝應用程式／加到主畫面」，或用站內「我的」頁的安裝掣。

唔使經 App Store，唔使註冊。

## 本地運行

任何靜態檔案伺服器都得，例如：

```bash
python3 -m http.server 8000
# 開 http://localhost:8000/
```

Service Worker 只會喺 HTTPS 或 localhost 註冊；直接用 `file://` 開只會玩到遊戲，冇離線快取。

## 限制（老實講）

- 好友連線私人房係下一批，暫時未接通；依家同 AI 玩，或者同身邊朋友輪流用同一部機。
- 麻雀、鋤大D、鬥地主等係簡化規則版，唔係完整職業規則；每款規則頁有寫明。
- 離線只限單機遊戲；首次開啟同檢查更新需要網絡。
- 紀錄存喺裝置本機，清除瀏覽器資料會一併清走。
- 名稱商標／域名未正式查冊。

## 私隱與授權

冇廣告、冇第三方追蹤、冇外部請求；所有遊戲邏輯同素材都係原創，喺你部裝置運行。

開源，MIT License（見 [LICENSE](LICENSE)）。產品比較同定位見 [docs/product-comparison.md](docs/product-comparison.md)。

---

# RetroRoom HK (English)

19 nostalgic Hong Kong games in your browser — no download, no sign-up, tap and play. Big text and big buttons for elders and beginners. Installable as a PWA (Add to Home Screen) for full-screen play.

**Free, no ads, for everyone.** Virtual chips are for entertainment only: no cash value, cannot be bought, exchanged or withdrawn, and there are no prizes. Chips reset for free.

## Features

- **All 19 games playable** (complex games are clearly labelled simplified-rules versions)
  - Cards (8): Swap 13 Cards, 13 Cards, Bull Bull, Big Two, Fight the Landlord, Dragon Gate, Sevens, Blackjack 21
  - Mahjong (3): Hong Kong Mahjong, Horse Mahjong, Taiwan Mahjong
  - Classics (4): Pai Gow, Fish-Prawn-Crab, Liar's Dice, Wei Mei
  - Board games (4): Aeroplane Chess, Jungle (Dou Shou Qi), Marble Chess, Peaceful World
- Solo AI opponents, hint button, AI difficulty levels
- Search, category/difficulty filters, popular / recently played / favourites
- General mode (big & simple) + Advanced mode (hints & stats)
- Traditional Chinese (HK) / Simplified Chinese / English, remembered
- Accessibility: text size, high contrast, reduce motion, keyboard support, optional sound/vibration
- Mobile bottom five-tab layout, full-screen game view; desktop sidebar
- Favourites, records, chips and settings stay on your device (localStorage), never uploaded
- PWA: first open needs a network; afterwards all 19 solo games work offline, with gentle update prompts

## Install as a WebApp

- **iPhone/iPad Safari**: Share → Add to Home Screen.
- **Android Chrome**: browser menu → Install app / Add to Home screen, or use the install button on the My page.

No app store, no account.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

The service worker registers only on HTTPS or localhost.

## Limitations

- Private rooms with friends are a later batch, not connected yet; play against AI or pass-and-play on one device.
- Mahjong, Big Two, Fight the Landlord etc. use simplified rules, stated on each game's rules page.
- Offline covers solo games only; first open and update checks need a network.
- Records live on your device; clearing browser data removes them.
- Trademark/domain not formally cleared yet.

## Privacy & licence

No ads, no third-party tracking, no external requests. All game logic and artwork are original and run on your device.

Open source under the MIT License (see [LICENSE](LICENSE)). See [docs/product-comparison.md](docs/product-comparison.md) for product positioning.
