# deploy dalı

Bu dal otomatik üretilir: `main` dalına her push'ta GitHub Actions
`npm run build` çalıştırır ve `dist/` çıktısını buraya yazar.
Elle düzenlenmez; değişiklik `main` dalında yapılır.

Sunucu (cPanel, /home/reelkitc/teknolojici15.com) bu dalı cron ile çeker:

    git fetch origin deploy && git reset --hard origin/deploy
