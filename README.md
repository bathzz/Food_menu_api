# Food Menu API

Laravel API for a food menu with food, drink, snack, dessert, popular food, and all-menu endpoints.

## Requirements

- PHP 8.2+
- Composer
- Node.js and npm

The default configuration uses SQLite, so MySQL is not required for local development.

## Setup

```bash
cp .env.example .env
composer install --no-dev
php artisan key:generate
composer run db:setup
```

`composer run db:setup` creates the SQLite database, runs all migrations, and loads the sample menu data. To rebuild the local database from scratch later, run the same command again.

Start the API with:

```bash
composer run serve:mobile
```

The API is available at `http://127.0.0.1:8001/api`.

For a physical phone, connect the phone and Mac to the same Wi-Fi, find the Mac's local IP, and use it in Flutter:

```bash
ipconfig getifaddr en0
```

For example, if the command returns `192.168.1.20`, use `http://192.168.1.20:8001/api/foods`. Android emulators use `http://10.0.2.2:8001/api/foods`; iOS simulators use `http://127.0.0.1:8001/api/foods`.

## Endpoints

- `GET|POST /api/foods`
- `GET|POST /api/drinks`
- `GET|POST /api/snacks`
- `GET|POST /api/desserts`
- `GET|POST /api/popularfoods`
- `GET|POST /api/_all_foods`

POST requests accept `name`, `description`, `price`, and `image`; food-like entries also accept `duration`.
