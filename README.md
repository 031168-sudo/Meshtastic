# Meshtastic CI: M1NL Heltec V4 RU + pairing screen fix

Сборка прошивки для Heltec V4.3 (`heltec-v4`), совместимая с
`heltec-v4-m1nl-ru`:

- база: `m1nl/meshtastic-firmware`, ветка `esp_light_sleep_release_stable`,
  коммит `0ff5555a0` (динамический light sleep, как в текущей M1NL);
- `-D OLED_RU` — русский шрифт/кириллица на OLED;
- патч фикса залипания экрана BLE-спаривания:
  - `Screen.cpp`: `Cmd::STOP_ALERT_FRAME` возвращает обычные кадры (`setFrames()`);
  - `NimbleBluetooth.cpp`: `clearPairingDisplay()` вызывается при завершении
    аутентификации и при disconnect.

## Запуск

GitHub Actions → **Build M1NL Heltec V4 RU (pairing fix)** → Run workflow.
Можно переопределить `m1nl_ref`. Артефакт:
`m1nl-heltec-v4-ru-pairfix-<ref>` (factory/app bin, manifest, littlefs),
хранится 14 дней.

Сборка выполняется на `ubuntu-latest`; локально ничего не собирается.
Секреты и ключи канала в репозиторий не кладутся.
