# Askeza Diary

![License](https://img.shields.io/badge/license-MIT-green)

**Askeza Diary** is a Telegram bot that helps users record and track their daily asceses (practices), with the ability to create custom ascese types.

## About the Project

"Askeza Diary" is designed for those who want to structure their self-improvement practices. The bot allows you to:
- Add asceses.
- Create custom ascese types.
- Generate a report of completed activities over the past 7 days.

## Try It

Try the bot on Telegram: [@askeza_day_bot](https://t.me/askeza_day_bot)

### Screenshots

| Main Menu | Adding an Ascese | List of Asceses | Settings |
|-----------|------------------|-----------------|----------|
| ![Main Menu](screenshots/main.jpg) | ![Adding an Ascese](screenshots/add_askeza.jpg) | ![List of Asceses](screenshots/askezas.jpg) | ![Settings](screenshots/settings.jpg) |

## How to Use

1. Find the bot on Telegram: [@askeza_day_bot](https://t.me/askeza_day_bot).
2. Launch it using the `/start` command.
3. Choose a category, ascese type, or create your own via the menu.
4. Specify the number of layers and add notes (optional).

## Technologies

- **Backend**: Django (Python 3.12), Django REST framework
- **Database**: PostgreSQL 17
- **Cache**: Redis
- **Deployment**: Docker and Docker Compose
- **Frontend**: Aiogram (inline keyboard)

## Project Structure

The project is structured as a Django application with a Telegram bot, divided into several modules for ease of development and maintenance. Key components:

```
    askeza-diary/
    ├── api/                   # API for data interaction
    ├── askeza/                # Core logic for asceses
    ├── dnevnik_askez/         # Django project settings
    ├── tg_bot/                # Telegram bot logic
    │   ├── handlers/          # Bot command handlers
    │   ├── keyboards/         # Interface keyboards
    │   └── utils/             # Utility functions
    ├── users/                 # User management
    ├── nginx/                 # Nginx configuration for production
    ├── static/                # Static files
    ├── media/                 # Media files
    ├── Dockerfile             # Docker configuration
    ├── docker-compose.yml     # Docker Compose configuration
    └── Pipfile                # Project dependencies
```

## Changelog

### [v1.2.0] 2025-09-11
#### Authorization via JWT token and Telegram user ID:
- **Before**: Authorization only via JWT.
- **Now**: Changed authorization logic using JWT and user_id.

### [v1.1.1] - 2025-09-01.09
#### Activity date generation:
- **Before**: Activity could be added the previous day.
- **Now**: Modified date generation logic to account for the user's time zone.

### [v1.1.0] - 2025-08-23
#### Custom Ascese Types
- **Before**: Asceses could only be added to system-defined types.
- **Now**: Users can create their own personal ascese types.

#### Migration to a Different UI Library
- **Before**: Used the `python-telegram-bot` library.
- **Now**: Migrated to the `aiogram` library.

### [v1.0.2] - 2025-08-13
#### Custom Time Zones
- **Need**: Different time zones were affecting the accuracy of day-of-week detection.
- **Now**: Users can set their own time zone in the settings.

#### "About the Bot" Menu Item
- **Need**: Provide information about the bot.
- **Now**: Added an "About the Bot" menu item next to "Settings".

#### Removed Welcome Message
- **Before**: The bot sent a welcome message on first launch.
- **Now**: The welcome text has been moved to the "About the Bot" menu.

### [v1.0.1] - 2025-08-11
#### Session Fix
- **Before**: After adding an ascese, the list didn't update or only showed the new entry.
- **Cause**: Cache in the StateMachine wasn't being cleared.
- **Now**: Cache is reset on every list update.

#### Unified Time Zones
- **Before**: Time zones were based on the server's local time.
- **Now**: All services use `TZ=UTC`.****

## Author
👤 Ivan Marchenko

🔗 [GitHub Project](https://github.com/ivan-march)  
🔗 [GitVerse Project](https://gitverse.ru/ivan-march)  
✉️ [ivanumarch@ya.ru](mailto:ivanumarch@ya.ru)  
📬 [Telegram](https://t.me/ivanumarch): @ivanumarch

## License

Documentation and media files are distributed under the MIT License. See [LICENSE](LICENSE).