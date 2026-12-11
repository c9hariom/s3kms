# s3kms

Full-stack demo for uploading files from a React front end to an Express backend, which stores them in **AWS S3** with **server-side encryption using AWS KMS** and records metadata in MongoDB.

## Structure

- `frontend/` – React (Create React App) upload UI (`FileUpload` component).
- `backend/` – Express 5 API: `POST /upload` (multer → S3 with `aws:kms` encryption), Mongoose models `File` and `Blog`.

## Setup

Create `backend/.env` (git-ignored):

```
MONGO_URI=
ACCESS_KEY=
SECRET_ACCESS_KEY=
```

Backend (listens on port 4000):

```
cd backend && npm install && node index.js
```

Frontend:

```
cd frontend && npm install && npm start
```

Notes: region (`eu-north-1`) and bucket name are hard-coded in `backend/aws/config.js` and `backend/routes/route.js`; change them for your account. Never commit real credentials.
