<p align="center">
  <img src="./docs/branding/libregate-logo.png" alt="LibreGate" width="144">
</p>

<h1 align="center">LibreGate Connect для Android</h1>

<p align="center">
  Клиент VPN-сервиса LibreGate для Android 6.0 и новее.
  <br>
  <a href="https://github.com/LibreGate/android-app/releases">Скачать APK</a> ·
  <a href="https://web.libregate.xyz">Личный кабинет</a> ·
  <a href="https://t.me/LibreGate_App">Telegram-бот</a> ·
  <a href="./PRIVACY_POLICY.ru.md">Конфиденциальность</a>
</p>

Вставьте ссылку на подписку, нажмите одну кнопку — и телефон подключён. Тариф, срок, трафик и
объявления сервиса видны на главном экране.

<p align="center">
  <img src="./docs/screenshots/home.png" alt="Главный экран" width="240">
  <img src="./docs/screenshots/servers.png" alt="Выбор сервера" width="240">
  <img src="./docs/screenshots/connected-dark.png" alt="Тёмная тема" width="240">
</p>

Версия для Windows, macOS и Linux — в репозитории
[LibreGate/releases](https://github.com/LibreGate/releases).

## Сборка

Нужны JDK 21, Go (ветка из `core/src/main/golang/go.mod`), Android SDK 35, NDK 29.0.14206865 и CMake.

```bash
git submodule update --init --recursive
./gradlew app:assembleStandardDebug -Pclod.abi=arm64-v8a
```

CI дополнительно накладывает патчи на Go и обновляет ядро — порядок шагов в
[build-check.yaml](.github/workflows/build-check.yaml).

Скриншоты для README рендерятся из кода: `./gradlew screenshots:testStandardDebugUnitTest` кладёт их в
`screenshots/build/screenshots/ru`, оттуда они переносятся в `docs/screenshots`.

## Выпуск

1. Поднять `versionName` и `versionCode` в `build.gradle.kts`, добавить секцию в `UPDATELOG.md`.
2. Отправить тег `android-v<versionName>`. Workflow `release.yml` соберёт, подпишет и опубликует APK,
   а затем обновит манифест, по которому приложение находит новые версии.

Настройки репозитория для выпуска:

| Тип | Имя | Значение |
| --- | --- | --- |
| Secret | `KEYSTORE_BASE64` | Хранилище ключа подписи в base64 |
| Secret | `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` | Доступ к ключу |
| Variable | `RELEASE_CERT_SHA256` | SHA-256 сертификата подписи: 64 hex-символа, можно с двоеточиями, регистр не важен |

Ключ подписи нельзя менять после первого выпуска: Android не поставит обновление с другой подписью.

## Основа и лицензия

LibreGate Connect — изменённая версия
[Clod Clash для Android](https://github.com/Mrvibecodic/clod-clash-android); изменения вносятся с
декабря 2026 года. Clod Clash вырос из
[ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid) и
ClashForAndroid (Kr328); история сохранена. Ядро —
[Clod Core](https://github.com/Mrvibecodic/clod-core), форк
[mihomo](https://github.com/MetaCubeX/mihomo).

GPL-3.0 — см. [LICENSE](LICENSE). Лицензии сторонних компонентов — в [NOTICE](NOTICE).
