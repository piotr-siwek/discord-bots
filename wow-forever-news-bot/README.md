# Forever news bot
Wysyła newsy o WoW: Forever z Wowheada na Discorda (webhook).

## Uruchomienie

Na GitHubie działa przez workflow w katalogu głównym repo (secret `WOW_FOREVER_WEBHOOK`).
Aby wysyłać na kilka kanałów, wpisz kilka URL-i webhooków oddzielonych przecinkiem (w secrecie lub w `.env`).
Lokalnie: skopiuj `.env.example` do `.env`, wklej webhook i `python bot.py`.
