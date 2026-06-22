# Cards Against Humanities 🃏

A self-hosted, peer-to-peer party game in the spirit of fill-in-the-blank card games — with **100% original cards** so there's nothing copyrighted to worry about. One person is the Judge each round; everyone else answers the prompt with the worst card in their hand. Funniest answer wins the round.

- **No server, no database, no sign-up.** Players connect device-to-device over WebRTC ([PeerJS](https://peerjs.com/)). The only thing you host is one static HTML file.
- **Works across phones and laptops** on different networks — just share a 4-letter room code.
- **One file.** `index.html` is the entire game.

---

## Put it online with GitHub Pages (≈2 minutes)

1. Create a new GitHub repo (e.g. `cards-against-humanities`).
2. Add `index.html` to the repo (drag-and-drop on github.com → **Add file → Upload files → Commit**).
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Pick branch `main` and folder `/ (root)`, then **Save**.
6. Wait ~1 minute. Your game is live at:
   `https://<your-username>.github.io/<repo-name>/`

Share that link with friends and you're done.

> Prefer the command line?
> ```bash
> git init && git add index.html README.md && git commit -m "Cards Against Humanities"
> git branch -M main
> git remote add origin https://github.com/<you>/<repo>.git
> git push -u origin main
> ```
> Then enable Pages in Settings as above.

---

## How to play

1. Everyone opens the link.
2. One person types a name and taps **Start a new room** — they become the host and get a **room code**.
3. Everyone else types a name + the code and taps **Join room** (or just opens the host's **Copy invite link**, which pre-fills the code).
4. Host picks a target score (3 / 5 / 7) and taps **Deal the cards**. You need **at least 3 players**.
5. Each round: the Judge sits out, everyone else picks card(s), the Judge picks the winner. First to the target score wins.

**Note:** because there's no server, the **host's device must stay open** for the game to run — they're the one relaying everything. If the host closes the tab, the game ends.

---

## Editing the cards

Open `index.html` and find the `PROMPTS` and `ANSWERS` arrays near the bottom `<script>`.

- **Answers** are plain strings.
- **Prompts** use `___` for each blank. For a prompt that needs two answer cards, either include two `___` or append `|2`, e.g. `"My band is called ___ and the ___."` or `"Two truths and a ___.|2"`.

Add as many as you like, commit, and Pages redeploys automatically.

---

## Troubleshooting

- **"No room with that code is live."** — The host hasn't created the room yet, the code was mistyped, or the host's tab is closed. Codes are case-insensitive and 4 letters/numbers.
- **Someone can't connect.** Very strict corporate/school firewalls occasionally block WebRTC. Try a phone on cellular data, or a different network.
- **The artifact preview in chat won't connect.** That's expected — the sandboxed preview blocks peer networking. It only works once it's hosted (GitHub Pages, or even opening the file from any normal web server).

---

Built to run anywhere static files can live. Have fun, and choose your friends accordingly.
