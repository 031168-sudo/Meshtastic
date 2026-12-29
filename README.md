# Meshtastic CI: M1NL Heltec V4 RU + pairing screen fix

Сборка прошивки для Heltec V4.3 (`heltec-v4`), совместимая с
`heltec-v4-m1nl-ru`:

- база: `m1nl/meshtastic-firmware`, ветка `esp_light_sleep_release_stable`,
  коммит `0ff5555a0` (динамический light sleep, как в текущей M1NL);
- `-D OLED_RU` — русский шрифт/кириллица на OLED;
- патч фикса залипания экрана BLE-спаривания:
  - `Screen.cpp`: `Cmd::STOP_ALERT_FRAME` возвращает обычные кадры (`setFrames()`);
  - `NimbleBluetooth.cpp`: `clearPairingDisplay()` вызывается при завершении
    аутентификации и при disconnect;
- патч уникального BLE IRK (`patches/m1nl-unique-ble-irk.patch`):
  - в `NimbleBluetooth::setup()` задаётся IRK, производный от eFuse MAC
    устройства, через `ble_hs_pvcy_set_our_irk()`, затем восстанавливаются
    peer IRK из bond store (`ble_hs_misc_restore_irks()`);
  - устраняет ошибку Windows BTHUSB Event 35 при спаривании двух ESP32
    (у NimBLE одинаковый IRK по умолчанию).

## Запуск

GitHub Actions → **Build M1NL Heltec V4 RU (pairing fix)** → Run workflow.
Можно переопределить `m1nl_ref`. Артефакт:
`m1nl-heltec-v4-ru-pairfix-irk-<ref>` (factory/app bin, manifest, littlefs),
хранится 14 дней.

Сборка выполняется на `ubuntu-latest`; локально ничего не собирается.
Секреты и ключи канала в репозиторий не кладутся.
