# Social Network

A social networking app built with Next.js, React, Go, and SQLite. Users can share posts, follow people, join groups, and chat in real time.

![Home feed with a post composer, recent posts, and suggested accounts](img/feed.png)

## Features

- Create an account, edit your profile, and choose whether it is public or private.
- Follow other users and manage incoming follow requests.
- Share posts with a selected audience, leave comments, and react to posts.
- Create groups, invite members, publish group posts, and organize events.
- Send direct and group messages over WebSockets and view notifications in the app.

## Run with Docker

With Docker running, build and start the app from the repository root.

```sh
docker build -t social-network .
docker run -d --name social-network \
  -p 127.0.0.1:3000:3000 \
  -p 127.0.0.1:8000:8000 \
  social-network
```

Open [localhost:3000](http://localhost:3000) and select **Register** to create an account. The frontend runs on port `3000` and connects to the Go API and WebSocket server on port `8000`.

The backend applies SQLite migrations at startup. By default, the container stores changes to the database and uploaded files in its writable layer. Stopping and restarting the same container preserves those changes. Removing the container discards them.

## Run locally for development

Install Node.js with npm, Go 1.23 or later, and a C compiler such as GCC for the SQLite driver. Make sure ports `3000` and `8000` are available.

Start the backend from the repository root in one terminal.

```sh
cd backend
CGO_ENABLED=1 go run .
```

Start the frontend from the repository root in another terminal.

```sh
cd frontend
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The local backend uses `backend/database/social_network.db` for SQLite and `backend/uploads/` for uploaded media.

## Screenshots

| Login | Registration |
| --- | --- |
| ![Login screen](img/login.png) | ![Registration screen](img/register.png) |

| Profile | Followers |
| --- | --- |
| ![Profile and privacy settings](img/profile.png) | ![Followers, following, and requests tabs](img/followers.png) |

| Groups | Chats |
| --- | --- |
| ![Group browser](img/groups.png) | ![Chats screen](img/chats.png) |

| Notifications |
| --- |
| ![Notifications screen](img/notifications.png) |
