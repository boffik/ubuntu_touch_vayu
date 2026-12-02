# ubuntu_touch_vayu
Ubuntu Touch 24.04 (Halium 16) port for the Poco X3 Pro (vayu)
### Что внутри / What is included

| | |
| --- | --- |
| устройство / device | POCO X3 Pro (`vayu`) |
| Halium | 16 |
| Ubuntu Touch | 24.04-2.x |

| ядро / kernel | 4.14.357-perf, `#3 SMP PREEMPT Thu Nov 12 14:16:23 MSK 2026` |
| vendor | Android 16, SDK 36, `V14.0.3.0.TJUMIXM` |

| ядро / kernel | .4.302-ut, `#22 SMP PREEMPT Tue Dec 1 21:31:24 MSK 2026` |
| vendor | Android 17, SDK 37, `V14.0.3.0.TJUMIXM` |

| отпечаток / fingerprint | Goodix, кнопка питания / power-button sensor |

Доступны / working:

* сканер отпечатка пальца (регистрация и распознавание) —
  fingerprint enrollment and identification;
* вход по коду с первого раза / single passcode prompt;
* Wi-Fi, звук, модем, камера, Waydroid, USB RNDIS + SSH на порту 8022.

---

## Требования / Requirements

* Разблокированный загрузчик / unlocked bootloader;
* тип файловой системы data - ext4 иначе не запустится ubuntu touch
* `adb` и `fastboot` (Android platform-tools) на компьютере;
* USB-кабель и заряд не ниже 50 %.

* Unlocked bootloader;
* `adb` and `fastboot` (Android platform-tools) on the host;
* A USB cable and at least 50 % battery.
<img width="520" height="1200" alt="screenshot20261127_182146094" src="https://github.com/user-attachments/assets/9349cab2-487a-4416-ab5c-1417686c986d" />
