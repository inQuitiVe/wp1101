# Web Programming, Fall 2021

Nine assignments from the Web Programming course at National Taiwan University. They lead step by step from a static page to a chat app that sends messages over WebSocket and stores them in MongoDB.

| Folder | App | Built with | Needs MongoDB |
|---|---|---|---|
| `hw1` | Photo album page | HTML, CSS | |
| `hw2` | Photo album where pictures can be added and deleted | JavaScript | |
| `hw3` | To-do list with filters | JavaScript without a framework | |
| `hw4` | The to-do list of `hw3`, rewritten in React | React | |
| `hw5` | Calculator | React | |
| `hw6` | Blackjack. The server deals the cards and decides who wins | React, Express | |
| `hw7` | Score records that can be added and searched | React, Express | yes |
| `hw8` | Chat room | React, WebSocket | yes |
| `hw9` | Chat with accounts and one tab per conversation | React, Express, WebSocket | yes |

`hw9_test` holds the first steps of a GraphQL version of `hw9`. `hack1` to `hack3` are the in-class hackathons, short exercises on starting code from the teaching team.

## Run it

`hw1` to `hw3` need no installation. Open `index.html` in a browser.

The other apps need [Node.js](https://nodejs.org). `hw4` and `hw5` start in their own folder:

```bash
npm install --legacy-peer-deps
NODE_OPTIONS=--openssl-legacy-provider npm start
```

`NODE_OPTIONS` is needed from Node 17 on, because the build tool of 2021 uses an older hash function.

`hw6` to `hw9` have a `frontend` and a `backend` folder. Start the front end as above, and the server in a second terminal:

```bash
cd backend
npm install --legacy-peer-deps
npm run server
```

The apps marked "yes" read the address of the database from `MONGO_URL`. Set it in `backend/.env`, or in `backend/password.env` for `hw7`. Both files are ignored by git.

## Credits

The teaching team of the course wrote the starting code and the tests of the hackathons. `hw9` builds on the chat room of a classmate. The pictures and the music in `hw1` and `hw2` come from the web.
