Fixiki Service — Bubblewrap-ready package
========================================

Файли в архіві:
- index.html — локальний PWA shell (редирект на ваш хост).
- manifest.json — PWA manifest.
- service-worker.js — простий service worker для кешування.
- twa-manifest.json — готовий до використання файл для bubblewrap (можна використовувати як шаблон).
- package.json — мінімальний package.
- .github/workflows/build.yml — GitHub Actions workflow для автоматичної збірки.

Інструкція — локальна збірка з Bubblewrap
----------------------------------------
1) Встановіть Node.js і Bubblewrap CLI:
   npm install -g @bubblewrap/cli

2) Ініціалізація проекту (якщо потрібно змінити параметри):
   bubblewrap init --manifest=https://avtoservisfiksiki-netizen.github.io/Srm-servis/manifest.json --packageId=ua.fixiki.cto --name="Fixiki Service" --launcherName="Fixiki Service" --url="https://avtoservisfiksiki-netizen.github.io/Srm-servis/"

3) Збірка:
   bubblewrap build

4) Для релізної збірки вам потрібен keystore (пояснення внизу).
   Створіть keystore:
     keytool -genkey -v -keystore release-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias fixiki_alias

5) Задайте змінні середовища або використайте опції bubblewrap для release build:
   bubblewrap build --mode=production --keystore=./release-keystore.jks --keystoreAlias=fixiki_alias

GitHub Actions
--------------
Файл `.github/workflows/build.yml` виконує:
- bubblewrap init
- встановлення Android SDK command line tools
- bubblewrap build
Результат збірки буде завантажено як артефакт.

Підпис і секрети (GitHub)
-------------------------
Щоб генерувати підписані APK/AAB в CI, додайте секрети в GitHub repo:
- KEYSTORE (Base64 вміст файлу .jks)
- KEY_ALIAS
- KEY_PASS
- STORE_PASS

Як згенерувати Base64 з keystore:
  base64 release-keystore.jks | pbcopy

Після додавання секретів — оновіть workflow для розпаковки keystore і передачі параметрів bubblewrap.

Потрібна допомога?
-----------------
Я можу:
- додати шаблон workflow, який підключає keystore зі секретів і будує релізний AAB/APK.
- допомогти налаштувати GitHub Secrets та запустити збірку.
