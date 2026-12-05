# User Profile Card Generator

A responsive full-stack application for creating a profile card from a name, short bio, and image URL.

## Features
- Form-based user input
- Frontend sends data using an HTTP `POST` request
- Express backend validates the submitted data
- Backend returns a JSON profile object
- Frontend displays the returned profile card
- Responsive layout for desktop and mobile

## Run locally

1. Install [Node.js](https://nodejs.org/).
2. Open this project folder in a terminal.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the server:

   ```bash
   npm start
   ```

5. Open `http://localhost:3000`.

## API

### `POST /api/profile`

Request body:

```json
{
  "name": "Alex Johnson",
  "bio": "Student and web development enthusiast.",
  "imageUrl": "https://example.com/profile.jpg"
}
```

Successful response (`201`):

```json
{
  "success": true,
  "message": "Profile card created successfully!",
  "profile": {
    "name": "Alex Johnson",
    "bio": "Student and web development enthusiast.",
    "imageUrl": "https://example.com/profile.jpg"
  }
}
```

The API returns `400` if a required field is missing or the image URL is invalid.

## Deploy online (GitHub + Render)

**Important:** GitHub Pages hosts static websites only. This project includes a Node.js backend, so deploy the complete project using Render. You can still store the source code in GitHub.

1. Create a GitHub repository and upload all files from this project.
2. Sign in to [Render](https://render.com/) and choose **New → Web Service**.
3. Connect your GitHub repository.
4. Set **Runtime** to `Node`, **Build Command** to `npm install`, and **Start Command** to `npm start`.
5. Click **Deploy**. Render will provide a public URL for your live application.

No environment variables are required. The server uses the `PORT` provided by Render.

## Project structure

```text
user-profile-card-generator/
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── package.json
├── server.js
└── README.md
```
