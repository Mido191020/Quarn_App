# Quran App

An Express and Pug application for browsing Quran-related content, including Surahs, Ayahs, Juz, and bookmarks. MongoDB data is accessed through Mongoose. The repository also contains CSV/data import utilities and Tailwind CSS source.

## Requirements

- Node.js and npm.
- MongoDB, either local or hosted.

## Configure

The app loads `config.env` from the project root. To use a non-default database, set:

```env
DATABASE=mongodb://127.0.0.1:27017/quran_app
```

When `DATABASE` is not set, the current application falls back to `mongodb://localhost/inventory_management_app`. Keep local configuration and database credentials out of version control.

## Run

```sh
npm install
npm start
```

Open `http://localhost:3000`. For development with automatic restarts, run `npm run dev`.

To rebuild CSS while editing styles:

```sh
npm run build:css
```

That script watches the Tailwind input and writes `public/stylesheets/output.css`.

## Data utilities

- `convertCsvToJson.js` converts source CSV data for use by the application.
- `importData.js` imports data into MongoDB.

Review the scripts and configure a database before running import operations. There is no automated test script in `package.json`.
