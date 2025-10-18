# Gamify-CS-Fundamentals
# 🍰 Cake Worlds — README (Short)

**Cake Worlds** is a fun, single-file D3.js app that turns CS study topics into floating bubble “worlds.” Each world (OS, DBMS, CN, etc.) has a cute cake-themed background and progress tracking.

---

### 🚀 Use

1. Open the `.html` file in any modern browser.
2. Click a **topic chip** (e.g. OS) to enter that world.
3. Click a bubble → open link.
4. Double-click → mark **Done** (confetti 🎉).
5. “Surprise Me 💥” → opens a random unsolved item.
6. Add / Import ➕ → paste new items.
7. Export ⬇ → download all as JSON.

---

### ⌨️ Shortcuts

* **S** — Surprise Me
* **R** — Recenter
* **A** — Add / Import

---

### 💾 Data

* Saved locally in your browser (`localStorage` → `cakeWorlds_v2`).
* Export/Import supports lines like:

  ```
  Title;URL;World;Difficulty
  ```

---

### 🧁 Worlds

OS • OOPs • DBMS • System Design • SDLC • Cloud • CN • SQL • ML • DL • NLP • etc.
Each has its own pastel cake background.

---

### ⚙️ Tech

* **D3.js v7**, no backend.
* Fully offline, accessible, reduced-motion aware.

---

### 🧹 Reset

Clear browser `localStorage` or bump `LS_KEY` in the code.

---

**Made for fun study tracking — no server, just cakes and bubbles.**
