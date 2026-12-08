# AI Caption Generator – Backend

A REST API for an AI-powered social media caption generator. The service accepts an uploaded image and creator preferences, uses Google's Gemini model to generate structured post content, and allows authenticated users to save and manage generated captions.

## Features

- Image-based content generation using the Google GenAI SDK (Gemini).
- Multipart image uploads handled with Multer.
- JPEG, PNG, WEBP, GIF, and AVIF image support (up to 10 MB).
- Configurable content type, mood, output length, and additional instructions.
- Structured output containing a hook, caption, call to action, keywords, and hashtags.
- JWT-based user registration, login, and protected routes.
- MongoDB persistence for user accounts and saved captions.
- Retrieve, search, update, and delete saved captions.
- Middleware including Helmet, CORS, and Morgan.
- Health-check endpoint.

## Tech Stack

- Node.js and Express 4
- MongoDB and Mongoose
- Google GenAI SDK (Gemini)
- Multer
- JSON Web Tokens (JWT) and bcryptjs
- Helmet, CORS, Morgan, dotenv

## Repositories

- Backend: https://github.com/yeshu10/CaptionBackend
- Frontend: https://github.com/yeshu10/CaptionFrontend

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB connection string
- Google Gemini API key

### Installation

```bash
git clone https://github.com/yeshu10/CaptionBackend.git
cd CaptionBackend
npm install
```

### Environment Variables

Create a `.env` file in the backend root and provide your own values:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
JWT_EXPIRES_IN=7d
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_supported_gemini_model
CLIENT_URL=http://localhost:5173
```

Never commit the real `.env` file or publish API keys, database credentials, or JWT secrets.

### Run Locally

Development:

```bash
npm run dev
```

Production:

```bash
npm start
```

The default local port is `5000`. The health endpoint is:

```text
http://localhost:5000/api/health
```

## API Reference

All endpoints are mounted under `/api`.

### Health

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Check API health |

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/auth/me` | Retrieve the authenticated user's details |
| PUT | `/auth/profile` | Update profile details |
| PUT | `/auth/me` | Update the authenticated user's details |

### Captions

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/captions/generate` | Generate content from an image |
| POST | `/captions/save` | Save generated content |
| GET | `/captions` | List saved captions |
| GET | `/captions/:id` | Retrieve a saved caption |
| PUT | `/captions/:id` | Update a saved caption |
| DELETE | `/captions/:id` | Delete a saved caption |

The saved-caption listing supports search/filter and pagination parameters such as `search`, `contentType`, `mood`, `page`, and `limit`.

## Generate Content

**Endpoint:** `POST /api/captions/generate`

**Request content type:** `multipart/form-data`

| Field | Required | Description |
| --- | --- | --- |
| `image` | Yes | Image file (JPEG, PNG, WEBP, GIF, or AVIF; max 10 MB) |
| `contentType` | No | Category such as Painting, Reel, Product, or Personal |
| `mood` | No | Tone such as Aesthetic, Funny, Professional, or Romantic |
| `length` | No | Short, Medium, or Long |
| `additionalInstructions` | No | Optional guidance for generation |

The response contains structured fields such as `hook`, `caption`, `cta`, `keywords`, and `hashtags`. A fallback response may include `isFallback: true`.

## Frontend Integration

The companion React app is configured through `VITE_API_BASE_URL`. For local development, it can point to `http://localhost:5000/api`.

## Implementation Notes

- MongoDB/Mongoose is used for persistent application data.
- The backend includes an in-memory MongoDB fallback path if the configured database connection is unavailable.
- Configure production secrets through your hosting provider's environment settings.
- Ensure the selected Gemini model is available to the configured API key.

## License

No license is currently specified in this repository. Add a license file if you intend to define reuse and distribution permissions.
