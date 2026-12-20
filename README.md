# Express.js + Multer File Upload (Backend)

Basic Express.js backend using Multer for single and multiple file uploads, ready for Postman testing.

## Run

```bash
npm install
npm start
```

Server runs at `http://localhost:3000`.

## Postman Testing

### 1. Single File Upload
- **Method:** `POST`
- **URL:** `http://localhost:3000/upload/single`
- **Body:** `form-data`
- **Key:** `file` (type: `File`)

### 2. Multiple File Upload (max 5)
- **Method:** `POST`
- **URL:** `http://localhost:3000/upload/multiple`
- **Body:** `form-data`
- **Key:** `files` (type: `File`, select multiple files)
