## Taco Town Backend (Express + EJS)

A simple Node.js/Express app serving taco recipes with an EJS view and static assets. Users can select a taco type and see recipe details rendered on the page.

### Features
- **Express 5** server on port 3000
- **EJS** templating for the main view
- **Static assets** served from `json/public`
- **Recipe data** embedded in the server and mirrored in `json/recipe.json`

### Project Structure
```
Taco town backend project/
├─ json/
│  ├─ index.js            # Express app entrypoint
│  ├─ package.json        # App metadata and dependencies
│  ├─ public/             # Static assets (served by Express)
│  │  └─ styles/main.css
│  ├─ views/
│  │  └─ index.ejs        # Main EJS view
│  └─ recipe.json         # Recipe dataset (reference copy)
└─ README.md
```

### Prerequisites
- Node.js 18+ (recommended)

### Install
Run commands from the `json` directory:

```bash
cd "json"
npm install
```

### Run
```bash
node index.js
```

The server starts on `http://localhost:3000`.

### Usage
- Navigate to `http://localhost:3000` to load the main page.
- Submit the form with one of the following choices to see a recipe rendered:
  - `chicken`
  - `beef`
  - `fish`

Example request (form-url-encoded):

```bash
curl -X POST http://localhost:3000/recipe \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "choice=chicken"
```

### API Endpoints
- `GET /` → Renders `views/index.ejs`.
- `POST /recipe` → Accepts `choice` (one of `chicken`, `beef`, `fish`) and re-renders the page with the selected recipe.

### Tech Stack
- Express 5
- EJS
- body-parser

### Notes
- The running app references an inline `recipeJSON` inside `index.js`. The `json/recipe.json` file mirrors this data for reference and future use.
- Static files are served from `json/public` via `express.static("public")`.

### Scripts
The project currently has no `start` script. You can add one in `json/package.json` for convenience:

```json
{
  "scripts": {
    "start": "node index.js"
  }
}
```

Then run:

```bash
npm run start
```

### Development Tips
- If you change EJS templates or CSS, simply refresh the browser.
- If you change server code (`index.js`), restart the server.

### License
ISC


