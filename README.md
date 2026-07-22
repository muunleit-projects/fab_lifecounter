# ⚔️ FAB Life Counter

A premium, high-performance **Progressive Web App (PWA)** designed specifically for **Flesh and Blood** and other trading card games. Built with a focus on raw speed, visual aesthetics, and physical playability at the game table.

**🌐 Live Demo:** [https://fab-lifecounter.fly.dev/](https://fab-lifecounter.fly.dev/)

---

## 📱 Progressive Web App (PWA)

This application is fully PWA-ready, enabling installability and native-app behavior on mobile devices and desktops. Once cached, it operates entirely offline.

### Installation Guide

#### **On iPhone / iPad (iOS)**
1. Open the [Live Demo](https://fab-lifecounter.fly.dev/) in **Safari**.
2. Tap the **Share** button (square with an up arrow).
3. Scroll down and select **"Add to Home Screen"**.
4. Tap **Add** in the top-right corner.

#### **On Android (Chrome)**
1. Open the [Live Demo](https://fab-lifecounter.fly.dev/) in **Chrome**.
2. Tap the **three dots** menu in the top-right corner.
3. Select **"Install app"** or **"Add to Home screen"**.

#### **On Desktop (Chrome / Edge / Safari)**
1. Open the [Live Demo](https://fab-lifecounter.fly.dev/) in your browser.
2. Click the **Install** icon in the address bar (usually on the right side).

---

## ✨ Features

- 🔄 **Mirrored UI Layout**: Purpose-built for two-player face-to-face setups. The Player 1 zone is rotated 180° for effortless reading from both sides of the table.
- ⚡ **Smart Hold & Auto-Accelerate**: Press and hold `+` or `-` buttons to adjust life totals quickly. The longer you hold, the faster the counter changes, saving time during large life changes.
- 🔢 **Visual Delta Indicators**: Dynamically displays temporary change values (e.g. `-5` or `+3`) before committing them to the main counter, so players never lose track.
- 📜 **Smart Game History**: Automatically logs point adjustments. Rapid, consecutive clicks are merged into single historic events (with precise timestamps) to keep the log clean.
- 🎨 **Dynamic Complementary Themes**: Generates distinct, complementary HSL colors for each player at the start of every session to ensure maximum contrast and aesthetic appeal.
- 🔌 **Screen Wake Lock API**: Automatically prevents mobile devices from sleeping or locking during long, intense card matches.
- 💎 **Premium Glassmorphic Design**: Modern typography using the *Outfit* Google font, sleek CSS glassmorphism, subtle micro-animations, and full viewport coverage (`100dvh`) to bypass mobile address bar glitches.

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v18 or higher)
- **npm** or **yarn**

### Local Development Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/muunleit-projects/fab_lifecounter.git
   cd fab_lifecounter
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the local development server:**
   ```bash
   npm run dev
   ```
   Open your browser and navigate to `http://localhost:5173`.

4. **Build the production bundle:**
   ```bash
   npm run build
   ```
   The compiled assets will be built into the `dist/` directory.

---

## 🐳 Docker Containerization

To run the application locally inside a container, use the Dockerfile located in the `deploy/` directory:

```bash
# Build the Docker image from the project root
docker build -t fab-lifecounter -f deploy/Dockerfile .

# Run the container
docker run -p 8080:80 fab-lifecounter
```
Open `http://localhost:8080` to access the containerized application.

---

## 🛠 Tech Stack & Architecture

- **Vite**: Lightweight, extremely fast frontend builder.
- **Vanilla JavaScript**: Zero heavy frameworks, optimized for instant responsiveness.
- **Vanilla CSS**: Designed with CSS variables, Flexbox/Grid, and media queries for fluid scaling.
- **Service Workers**: Located in `public/sw.js` using a *Stale-While-Revalidate* strategy.

> [!TIP]
> When updating static assets (such as style.css or main.js), remember to increment the `CACHE_NAME` version in `public/sw.js`. This notifies the client browser to purge its old cache and download the updated files.

---

## 🚀 Deployment

The project is configured to deploy to [Fly.io](https://fly.io) automatically via GitHub Actions whenever changes are pushed to the `main` branch (see `.github/workflows/deploy.yml`).

For manual deployment, use the Fly CLI:
```bash
fly deploy --config deploy/fly.toml --dockerfile deploy/Dockerfile
```

See [deploy/DEPLOYMENT.md](file:///Users/wessel/Programmieren/Go/fab_lifecounter/deploy/DEPLOYMENT.md) for more deployment details.

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](file:///Users/wessel/Programmieren/Go/fab_lifecounter/LICENSE) file for details.

---

*Built for players, by players. ⚔️*
