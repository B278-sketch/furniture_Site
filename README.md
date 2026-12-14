# Bushra Furniture Website

## Run on Windows

1. Extract this ZIP file.
2. Open the extracted `bushra-furniture-project-humanized` folder in VS Code.
3. Confirm `.env` is alongside `server.js`.
4. Make sure MongoDB Server is running.
5. Open VS Code Terminal (`Terminal > New Terminal`).
6. Run these commands one at a time:

   ```bash
   npm install
   npm start
   ```

7. Open http://localhost:3000 in your browser.

## Database

The included `.env` connects to local MongoDB using `mongodb://127.0.0.1:27017/bushra_furniture`. This is a local database connection string, not a public website address.

## Initial local admin login

- Email: `admin@bushrafurniture.com`
- Password: `ChangeMe123!`

Change the password before deploying publicly. Never upload `.env` to GitHub.
