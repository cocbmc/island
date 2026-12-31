# island
Add Notch or Dynamic island for your Windows! 

<img width="800" height="450" alt="2026-12-3007-58-17-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/03ce0653-a7a8-45ba-bafd-5a44c57c8995" />

# Islandy

[Русский](#русский) · [English](#english)

---

## Русский

Динамический островок для Windows в стиле Dynamic Island. Он живёт у верхнего края экрана, показывает музыку, активность микрофона и камеры, а также хранит историю буфера обмена. Настройки открываются в окне в стиле macOS System Settings.

### Запуск

- `Islandy.exe` — готовая программа одним файлом. Установка не нужна: запустите файл, и островок появится вверху экрана.

### Возможности

- **Два режима островка**
  - **Dynamic Island** — отдельная плашка со скруглёнными углами вверху экрана.
  - **Notch** — плашка, прикреплённая к верхнему краю экрана, с плечами по бокам.
- **Управление музыкой** — берёт текущий трек из системных медиа-сессий Windows (браузеры, Spotify, Telegram и другие плееры). В компактном виде показывает обложку, название трека и эквалайзер. По клику раскрывается плеер: таймлайн, play/pause, предыдущий и следующий трек.
- **Индикаторы активности**
  - Оранжевая пульсирующая точка справа от островка — какая-то программа использует микрофон.
  - Светло-зелёная пульсирующая точка слева от островка — какая-то программа использует камеру или показывает экран.
- **Буфер обмена** — история копирования до 40 записей: текст, файлы, папки, изображения, видео и аудио.
  - Левый клик по островку открывает историю. Если играет музыка, сначала открывается плеер; вкладки переключаются колесом мыши или клавишами `↑` / `↓`.
  - При копировании появляется уведомление «Text copied» или «File / Folder / Image / Video / Audio copied» на 1 секунду. У уведомления есть кнопка открытия местоположения и галочка закрытия.
  - Правый клик по карточке открывает меню: «Закрепить» / «Открепить», «Вставить», «Удалить».
  - Закреплённые карточки остаются наверху. История и закрепления сохраняются между запусками.
  - Записи можно перетаскивать, вставлять и удалять. При вставке появляется уведомление «Item pasted».
- **Скриншот** — по клавише `F2`. Файл сохраняется в `Изображения\Screenshots`.
- **Несколько экранов** — островок можно поставить на любой монитор.
- **Окно настроек** — открывается правым кликом по островку или горячей клавишей. Разделы: Островок, Вид, Звук и микрофоны, Поведение, Горячие клавиши, О программе. Тема: светлая, тёмная или как в системе.

<img width="974" height="704" alt="image" src="https://github.com/user-attachments/assets/19a74b3e-1cbc-4150-bb11-1f7653feb1bc" />

### Горячие клавиши

| Клавиши | Действие |
| --- | --- |
| `Ctrl + Shift + S` | Открыть настройки |
| `Ctrl + Shift + C` | Открыть буфер обмена |
| `F2` | Скриншот |
| `Ctrl + Win` | Скрыть или показать островок |
| `Win + CapsLock` | Переключить режим: Dynamic Island / Notch |
| `Win + Alt` | Переключить режим: Dynamic Island / Notch |

Правый клик по компактному островку управляет музыкой: левая треть — предыдущий трек, середина — play/pause, правая треть — следующий трек.

### Где хранятся данные

```
%APPDATA%\Islandy\dynwindows.json   — настройки
%APPDATA%\Islandy\clipboard.json    — история буфера обмена и закрепления
```

Приложение следит за файлом настроек. Если сохранить настройки в окне, островок применит их сразу, закрывать программу не нужно.

### Требования

- Windows 10 версии 2004 (сборка 19041) или новее, Windows 11.
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) — только для сборки из исходников.

### Сборка из исходников

### Технологии

C#, WPF, .NET 8, NAudio, Windows Media Control (GSMTC), Win32 API, DWM (Acrylic).


---

## English

A Dynamic Island style widget for Windows. It sits at the top edge of the screen, shows music, microphone and camera activity, and keeps a clipboard history. Settings open in a macOS System Settings style window.

### Run

- `Islandy.exe` — the full program in one file. No installation is needed: run the file and the island appears at the top of the screen.

### Features

- **Two island modes**
  - **Dynamic Island** — a separate pill with rounded corners at the top of the screen.
  - **Notch** — a pill attached to the top edge of the screen, with shoulders on both sides.
- **Music control** — reads the current track from Windows media sessions (browsers, Spotify, Telegram and other players). In compact mode it shows the cover, track title and an equalizer. Click to open the player: timeline, play/pause, previous and next track.
- **Activity indicators**
  - Orange pulsing dot on the right of the island — a program uses the microphone.
  - Light green pulsing dot on the left of the island — a program uses the camera or shows the screen.
- **Clipboard** — copy history with up to 40 entries: text, files, folders, images, video and audio.
  - Left click on the island opens the history. If music is playing, the player opens first; switch tabs with the mouse wheel or the `↑` / `↓` keys.
  - On copy, a notification shows "Text copied" or "File / Folder / Image / Video / Audio copied" for 1 second. The notification has a button to open the file location and a check mark to close it.
  - Right click on a card opens a menu: "Pin" / "Unpin", "Paste", "Delete".
  - Pinned cards stay at the top. History and pins survive restarts.
  - Entries can be dragged, pasted and deleted. A paste shows the "Item pasted" notification.
- **Screenshot** — press `F2`. The file is saved to `Pictures\Screenshots`.
- **Multiple monitors** — put the island on any display.
- **Settings window** — open it with a right click on the island or with a hotkey. Sections: Island, Appearance, Sound and microphones, Behavior, Hotkeys, About. Theme: light, dark or system.

<img width="974" height="704" alt="image" src="https://github.com/user-attachments/assets/2ecaeff7-5a44-4bc5-aea2-dd7f49a4405d" />

### Hotkeys

| Keys | Action |
| --- | --- |
| `Ctrl + Shift + S` | Open settings |
| `Ctrl + Shift + C` | Open clipboard |
| `F2` | Screenshot |
| `Ctrl + Win` | Hide or show the island |
| `Win + CapsLock` | Switch mode: Dynamic Island / Notch |
| `Win + Alt` | Switch mode: Dynamic Island / Notch |

Right click on the compact island controls music: left third — previous track, middle — play/pause, right third — next track.

### Data location

```
%APPDATA%\Islandy\dynwindows.json   — settings
%APPDATA%\Islandy\clipboard.json    — clipboard history and pins
```

The app watches the settings file. When you save settings in the window, the island applies them at once; no restart is needed.

### Requirements

- Windows 10 version 2004 (build 19041) or later, Windows 11.
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) — only to build from source.


### Technologies

C#, WPF, .NET 8, NAudio, Windows Media Control (GSMTC), Win32 API, DWM (Acrylic).

