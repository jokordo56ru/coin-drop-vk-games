# COIN DROP — VK Games

Отдельная VK-сборка игры COIN DROP. Игровая логика и баланс перенесены из репозитория `coin-drop-pikabu`; Pikabu-версия не изменяется.

## VK integration

- VK Bridge is loaded by the VK build adapter.
- Startup uses `VKWebAppInit`.
- Progress is read/written through `VKWebAppStorageGet` and `VKWebAppStorageSet`, with localStorage as an offline fallback.
- Rewarded video uses `VKWebAppCheckNativeAds` and `VKWebAppShowNativeAds` with `ad_format: "reward"`.
- Interstitial ads use `VKWebAppShowNativeAds` with `ad_format: "interstitial"`, requested after 120 seconds of active gameplay and retried after a temporary failure.
- Gameplay simulation and audio pause while an ad is displayed and resume afterward.

## Important

This is the initial VK port. It still requires a browser test inside the VK Games sandbox, including storage persistence and both ad formats. The VK app must have advertising enabled in the developer cabinet for real ad delivery.

Before moderation, also run a blind first-session test. The first screen currently opens the game menu; the onboarding should make the goal and the main loop (drop coins, earn from collisions, merge matching coins, improve the board) clear without author explanations.

## Source

Original gameplay source: https://github.com/jokordo56ru/coin-drop-pikabu
