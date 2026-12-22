# 🏍️ Ghat Rider

**Ghat Rider** is a 2D motorcycle hill-riding game that runs directly in a web browser. Ride across hilly terrain, balance your bike, collect coins and diamonds, manage fuel, complete distance milestones, and unlock new bikes and road environments.

Built using **HTML, CSS, and Vanilla JavaScript**, the game uses HTML5 Canvas for rendering and a physics simulation for bike movement. It also supports Progressive Web App (PWA) installation on compatible devices.

---

## 🎮 Game Features

- **Physics-based Hill Riding** – Accelerate, brake, jump, rotate in the air, and land safely on uneven terrain.
- **10 Road Environments** – Village, Desert, Snow, Forest, Night, Beach, Volcano, Autumn, Moon, and Candy.
- **10 Different Bikes** – Desi Commuter, City Scooty, Village Miler, Royal Thumper, Street 150, Track 155, Highway Cruiser, Metro Scooty, Night Street, and Gold Racer.
- **Bike Shop** – Unlock and select different bikes using in-game coins and diamonds.
- **Road Shop** – Unlock different environments.
- **Engine Upgrades** – Upgrade the engine up to Level 5 to improve acceleration.
- **Collectibles** – Collect coins, diamonds, and fuel during gameplay.
- **Distance Milestones** – Reach distance goals to earn bonus coins.
- **Achievements** – Earn rewards by reaching longer distances.
- **Revive System** – Spend 5 diamonds to continue a run after crashing, when eligible.
- **Local Progress Saving** – Coins, diamonds, best distance, unlocked bikes, roads, and engine level are saved using browser localStorage.
- **Responsive Controls** – Keyboard controls for desktop and touch controls for mobile.
- **PWA Support** – Install the game as an app on supported devices.
- **No Backend Required** – Runs as a client-side web application.

---

## 🕹️ Game Controls

### Desktop Controls

| Action | Keyboard |
|---|---|
| Accelerate | Right Arrow / D |
| Brake | Left Arrow / A |
| Rotate in Air | Hold Accelerate or Brake |
| Pause / Menu | Click Menu Button |

### Mobile Controls

- Touch and hold the right half of the game screen to accelerate.
- Touch and hold the left half of the game screen to brake.
- Use the Menu button to pause or return to the main menu.

**Tip:** Control your speed before steep slopes and try to land with your bike balanced.

---

## 🪙 Coins, Diamonds and Progression

| Item | Description |
|---|---|
| Coins | Earn coins by collecting them during rides. |
| Diamonds | Collect diamonds for special purchases and revives. |
| Fuel | Refill your bike's fuel. |
| Flips | Perform successful rotations to earn bonus coins. |
| Distance Milestones | Earn bonus coins every 250 meters. |
| Achievements | Earn larger rewards at 400-meter milestones. |
| Revive | Spend 5 diamonds to continue after a crash. |

---

## 🛠️ Technologies Used

- **HTML5** – Structure of the game.
- **CSS3** – Styling and responsive user interface.
- **JavaScript (Vanilla)** – Game logic, physics, controls, scoring, and progression.
- **HTML5 Canvas** – Game rendering and visual effects.
- **LocalStorage** – Save player progress locally.
- **Web App Manifest** – PWA configuration.
- **Service Worker** – Application-shell caching and offline support.

---

## 📁 Project Structure

```text
GHAT-RIDER-APP/
│
├── index.html
│
├── manifest.webmanifest
│
├── sw.js
│
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    └── maskable-512.png
```

### File Description

- **index.html** – Contains the complete game interface, CSS, JavaScript, Canvas rendering, physics, controls, and game functionality.
- **manifest.webmanifest** – Contains PWA application information and icon configuration.
- **sw.js** – Handles service worker registration and caching.
- **icons/** – Contains application icons for supported devices.

---

## 🚀 How to Run the Project

### Method 1: Open Directly

1. Download or clone the repository.
2. Open the project folder.
3. Double-click the `index.html` file.
4. The game will open in your browser.
5. Start playing!

### Method 2: Using a Local Server

If Python is installed, open the project folder in the terminal and execute:

```bash
python -m http.server 8000
```

Now open the following URL in your browser:

```text
http://localhost:8000
```

---

## 🌐 Deploy on GitHub Pages

1. Create a repository on GitHub.
2. Upload all project files and folders.
3. Open your repository settings.
4. Navigate to **Settings → Pages**.
5. Select **Deploy from a branch**.
6. Choose the `main` branch.
7. Select the root folder `/`.
8. Click Save.
9. Wait for GitHub Pages deployment.

Your game will be available through the GitHub Pages URL.

---

## 📲 Progressive Web App (PWA)

Ghat Rider supports Progressive Web App functionality.

- Install the game on supported mobile and desktop browsers.
- Launch the game from the installed app icon.
- Service Worker caches the application shell.
- Previously cached resources can remain available offline.

PWA installation and offline behaviour depend on browser support and successful initial caching. HTTPS or localhost is required for service workers.

---

## 💾 Game Progress Saving

The game uses browser LocalStorage with the following key:

```javascript
ghatRider
```

Player progress includes:

- Total coins
- Total diamonds
- Best distance
- Engine upgrade level
- Selected bike
- Selected road environment
- Unlocked bikes
- Unlocked roads

**Note:** Game progress is stored locally in the browser. Clearing browser data or changing devices may remove or prevent access to saved progress.

---

## 🔍 Project Highlights

- Simple and attractive 2D motorcycle gameplay.
- Multiple bikes and road environments.
- Physics-based bike movement and balancing.
- Coin and diamond collection system.
- Upgrade and achievement system.
- Responsive desktop and mobile controls.
- Installable PWA support.
- No backend or database requ
ired.

---

## 📄 License

No license file is currently included in this repository. Add a LICENSE file if you wish to publish the project under a specific open-source license.

---

## 🏁 Enjoy the Ride!

**Ghat Rider – Ride the Hills, Collect Rewards, and Become the Ultimate Rider!** 🏍️

---

## Developed By : Bhushan Ahire

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="1600" height="739" alt="image" src="https://github.com/user-attachments/assets/470b704a-6ed6-4edf-a772-2774cfa2aaa4" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="1600" height="739" alt="image" src="https://github.com/user-attachments/assets/eda35500-bdd6-4850-b660-1f2e3c85e856" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="1600" height="739" alt="image" src="https://github.com/user-attachments/assets/57a8560e-8de1-43ae-a892-b8e748266b20" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="1600" height="739" alt="image" src="https://github.com/user-attachments/assets/1d477797-2591-4512-aeb1-4e486da52964" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="1600" height="739" alt="image" src="https://github.com/user-attachments/assets/43abfe5f-b785-4fe6-9f7b-139f432298b1" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="1600" height="739" alt="image" src="https://github.com/user-attachments/assets/d72b1a77-74a1-47a9-957e-2effcda20e10" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="1600" height="739" alt="image" src="https://github.com/user-attachments/assets/9e5398f4-24b1-45cf-9102-549040bb3f24" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
