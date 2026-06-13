# DecodeLabs | Project 3 — Database Integration

Part of the **DecodeLabs Internship Program (2026)** — Full Stack Development Track.

Database integration using MongoDB.

---

## What it does

- Stores user accounts (username, password, name) in MongoDB
- Stores each user's enrolled course selections (array of course IDs)

---

## Tech used

- **MongoDB** — NoSQL database running locally on `localhost:27017`
- **Mongoose** — ODM (Object Document Mapper) that connects Node.js to MongoDB

---

## Database

```
Host:     localhost
Port:     27017
Database: decodelabs
Collection: users
```

---

## Schema — User

```
{
  username:        String   (required, unique)
  password:        String   (required)
  name:            String
  enrolledCourses: [Number] (array of course IDs, default: [])
}
```

---

## Where the files live

The database connection and model are inside the `backend/` folder

```
backend/
  db.js              Connects to MongoDB using the URI from .env
  models/
    User.js          Mongoose schema and model for users
  .env               MONGO_URI=mongodb://localhost:27017/decodelabs
```

---

## CRUD operations in use

| Operation | Route | Mongoose method |
|---|---|---|
| Create | `POST /api/register` | `User.create()` |
| Read | `POST /api/login` | `User.findOne()` |
| Read | `GET /api/courses/enrolled` | `User.findOne()` |
| Update | `POST /api/courses/enroll` | `User.findOneAndUpdate()` |
| Delete | `DELETE /api/courses/enroll/:id` | `User.findOneAndUpdate()` with `$pull` |

---

*DecodeLabs Internship — 2026*
