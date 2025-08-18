### Backend Test Plan — Auth API

Preconditions: `MONGODB_URI`, `JWT_SECRET`, `PORT` configured; server on `http://localhost:3000`.

#### Register `POST /api/auth/register`
- 201 when given valid `{name,email,password}`; response omits password and includes id.
- 400 on invalid email, short password, or short name.
- 400 on duplicate email.

#### Login `POST /api/auth/login`
- 200 when valid credentials; returns `token` and `user` with `lastLogin` updated.
- 401 when wrong password or unknown email.
- 401 when `isActive=false` user attempts login.

#### Me `GET /api/auth/me`
- 200 with user (no password) when valid `Authorization: Bearer <token>`.
- 401 with missing, invalid, or expired token.
- 404 when token is valid but user does not exist.

#### Error Handling
- 500 handler returns JSON `{ message: 'Something went wrong!' }` on unhandled errors.
- 404 handler returns `{ message: 'Route not found' }` for unknown routes.


