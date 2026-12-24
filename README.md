<div align="center">

# CatCleaner

**Современная альтернатива AppCleaner для полного и безопасного удаления программ на macOS**

![macOS](https://img.shields.io/badge/macOS-13_Ventura%2B-334155?style=flat-square&logo=apple&logoColor=white)
![Universal Binary](https://img.shields.io/badge/Universal_Binary-Apple_Silicon_%7C_Intel-1d4ed8?style=flat-square&logo=apple&logoColor=white)
![Version](https://img.shields.io/badge/Версия-1.0-475569?style=flat-square)
![Size](https://img.shields.io/badge/Размер-1.98_MB-0f766e?style=flat-square)
![License](https://img.shields.io/badge/Лицензия-Freeware-1f2937?style=flat-square)

[**Скачать CatCleaner-1.0.dmg**](https://github.com/iceumbra-pro/CatCleaner/releases/download/v1.0/CatCleaner-1.0.dmg) | [**Страница на сайте**](https://iceumbra-pro.github.io/catcleaner/) | [**YouTube**](https://www.youtube.com/@iceumbra-pro)

</div>

---

## О приложении

**CatCleaner** - это бесплатный, лёгкий и мощный деинсталлятор программ для **macOS**, созданный как современная замена **AppCleaner**. Когда вы просто перетаскиваете программу в Корзину, в системе остаются гигабайты мусора: кэш, файлы настроек, контейнеры, логи, веб-хранилища и фоновые агенты.

CatCleaner работает на **новом нативном движке глубокой очистки**, написанном по современным технологиям Apple (**Swift, SwiftUI, Cocoa, UniformTypeIdentifiers**). Он находит и аккуратно выметает все следы удаляемой программы, при этом **строго защищает саму macOS и ваши личные файлы**. Без Electron, рекламы, подписок и телеметрии.

## Скриншоты

| Главное окно | Окно настроек |
| :---: | :---: |
| <img src="cat-cleaner-main.png" alt="CatCleaner - современная альтернатива AppCleaner для macOS с рыжим котиком" width="330"> | <img src="cat-cleaner-settings.png" alt="Настройки CatCleaner - выбор языка, темы и режима удаления мимо Корзины" width="330"> |

## Мощный движок глубокой очистки

- **Полное удаление хвостов программы:** ищет и очищает связанные кэши (`Caches`), настройки (`Preferences`, `ByHost`), `Application Support`, контейнеры (`Containers`, `Group Containers`), `Application Scripts`, сохранённые состояния (`Saved Application State`), логи и отчёты о сбоях (`Logs`, `CrashReporter`, `DiagnosticReports`), веб-данные (`WebKit`, `HTTPStorages`, `Cookies`), `LaunchAgents`, `PreferencePanes`, плагины, папки Darwin Cache/Temp, точные совпадения в `~/.config` / `~/.cache` и доступные для записи хвосты в `/Library`.
- **Распознавание встроенных помощников:** сканирует вложенные `LoginItems`, `XPCServices`, `PlugIns`, `Helpers`, `Frameworks` и подписанные App Groups, чтобы не пропустить скрытые остатки.
- **Умная работа с запущенными приложениями:** определяет, если программа ещё открыта, предлагает корректно закрыть её, выгружает пользовательские `LaunchAgents` через `launchctl bootout` и сбрасывает кэш `defaults`.
- **Два режима удаления на выбор:**
  1. **Безопасный режим (по умолчанию):** аккуратно перемещает приложение и все его хвосты в **Корзину (Кошик)** - при желании всё можно восстановить.
  2. **Безвозвратное удаление (мимо Корзины):** опциональный переключатель находится в **Настройках**, **выключен по умолчанию** и обязательно запрашивает подтверждение перед включением.
- **Железная защита системы и данных:** отказывается трогать системные программы macOS (`com.apple.*`, `/System/`, `/usr/`, `/bin/`, `/sbin/`, `/Library/Apple/`), критически важные папки (`Mail`, `Messages`, `Keychains`, `Safari`, `iCloud`, `.ssh`, `.gnupg`, `Documents`, `Desktop`, `Downloads`) и защищён от самоудаления.

## Удобство и дизайн

- **Простое управление:** перетащите `.app` прямо в окно или выберите через диалог (`Cmd + O`).
- **Анимированный рыжий котик:** весёлый талисман с метлой и мягким звуковым сигналом по завершении уборки.
- **3 языка интерфейса** (переключение на лету): русский, украинский, английский.
- **2 темы оформления:** светлая и тёмная.
- **Кнопка «Поверх всех окон»** в правом верхнем углу - удобно перетаскивать программы из Finder.
- **Автопроверка обновлений** через GitHub Releases (можно выключить в настройках).
- **Совместимость (Universal Binary):** Apple Silicon (серия M): macOS 13 Ventura - 27 Golden Gate и выше; Intel: macOS 13 Ventura - 26 Tahoe. Вес установщика всего **1.98 МБ**.

## Установка на macOS

1. Скачайте **`CatCleaner-1.0.dmg`** в разделе [**Releases**](https://github.com/iceumbra-pro/CatCleaner/releases/latest).
2. Откройте образ и перетащите **`CatCleaner.app`** в папку **Программы (Applications)**.
3. **Первый запуск (Gatekeeper):** попытайтесь открыть приложение, нажмите **Готово**, затем откройте *Системные настройки -> Конфиденциальность и безопасность -> Всё равно открыть* (на macOS 13-14 также работает правый клик -> *Открыть*).

**Проверка целостности (SHA-256):** выполните в Терминале `shasum -a 256 ~/Downloads/CatCleaner-1.0.dmg` и сравните результат со значением SHA-256 справа от файла в разделе Releases.

---

## English Overview - Modern AppCleaner Alternative for macOS

**CatCleaner** is a fast, free, native **macOS app uninstaller** built as a modern **AppCleaner alternative** (**Universal Binary** - Apple Silicon (M-series): macOS 13 Ventura - 27 Golden Gate and later; Intel: macOS 13 Ventura - 26 Tahoe). Built purely with **Swift, SwiftUI, and Cocoa** - zero Electron, zero ads, zero trackers, zero telemetry.

- **Deep leftover cleanup engine:** removes matching app caches, preferences (`Preferences`, `ByHost`), Application Support, Containers, Group Containers, Application Scripts, Saved Application State, logs, crash reports, WebKit/HTTPStorages/Cookies, LaunchAgents, Darwin user temp/cache folders, exact `~/.config` & `~/.cache` entries, and writable `/Library` leftovers (including embedded helper bundle IDs).
- **Safe by default + 2 removal modes:** moves apps and leftovers to **Trash** by default, with an optional **Delete permanently (skip Trash)** toggle inside Settings (off by default, confirmation required).
- **System protection:** blocks macOS system apps, critical user folders (Mail, Messages, Keychains, Safari, `.ssh`, `.gnupg`, Documents, Desktop, Downloads), and refuses to remove itself. Detects running apps, cleanly quits them on request, unloads user LaunchAgents, and clears cached `defaults`.
- **Cozy UX:** drag-and-drop or `Cmd+O`, animated ginger cat mascot, completion sound, Always on Top pin button, 3 live languages (EN/UK/RU), Light & Dark themes, and optional GitHub Releases update checks.

---

## Поддержка и обратная связь

- Страница на сайте: [iceumbra-pro.github.io/catcleaner/](https://iceumbra-pro.github.io/catcleaner/)
- YouTube (обзоры и обновления): [@iceumbra-pro](https://www.youtube.com/@iceumbra-pro)
- Почта (обратная связь и PayPal): `infiniti.enterprise@outlook.com` (копируется в один клик в окне настроек)
- Сообщить об ошибке или предложить идею: [GitHub Issues](https://github.com/iceumbra-pro/CatCleaner/issues)

> Все приложения IceUmbra полностью бесплатны и не содержат рекламы. Если наши приложения оказались для вас полезными и вам нравится то, что мы делаем, вы можете добровольно поддержать развитие проекта и выпуск новых версий через PayPal. Спасибо за вашу поддержку!

## Лицензия

**Freeware - Закрытый исходный код - Все права защищены © 2026 IceUmbra.**

Приложение бесплатно для скачивания и личного использования. Исходный код является закрытым. Модификация, распространение изменённых копий и коммерческая перепродажа без разрешения автора запрещены.
