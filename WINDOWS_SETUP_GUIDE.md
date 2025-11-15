# Windows Setup Guide - Crypto Orderbook

A complete step-by-step guide for running the Crypto Orderbook project on Windows with PowerShell.

---

## Prerequisites

Before starting, your friend needs to install three things:

### 1. Git for Windows
- **Download**: https://git-scm.com/download/win
- **Installation**: Run the installer and accept the defaults
- This allows you to download the project code

### 2. Go (1.22 or higher)
- **Download**: https://golang.org/dl
- **Installation**:
  1. Download the Windows installer (`.msi` file)
  2. Run the installer and accept the defaults
  3. Restart your computer after installation
- This is the backend runtime

### 3. Node.js (18 or higher)
- **Download**: https://nodejs.org (Get the LTS version)
- **Installation**:
  1. Download the Windows installer (`.msi` file)
  2. Run the installer and accept the defaults
  3. Restart your computer after installation
- This is for running the frontend

---

## Step 1: Verify Installation

Open **PowerShell** and check that everything is installed:

```powershell
go version
```

You should see something like: `go version go1.22.0 windows/amd64`

```powershell
node --version
```

You should see something like: `v18.x.x` or higher

```powershell
git --version
```

You should see something like: `git version 2.x.x`

If any command is not recognized, restart your computer and try again.

---

## Step 2: Clone the Project

Open PowerShell and choose a location to store the project (e.g., Desktop or Documents):

```powershell
git clone https://github.com/Havokyn/crypto-orderbook.git
cd crypto-orderbook
```

This downloads the entire project to your computer.

---

## Step 3: Start the Backend (Go Server)

The backend connects to crypto exchanges and streams live orderbook data.

In your current PowerShell window, run:

```powershell
go run .\cmd\main.go
```

**Expected output:**
```
Starting Crypto Orderbook Backend
Connecting to exchanges...
WebSocket server listening on ws://localhost:8086/ws
```

**Keep this window open!** The backend must be running for the frontend to work.

---

## Step 4: Start the Frontend (React App)

Open a **new PowerShell window** (don't close the first one with the backend).

Navigate to the frontend folder and start the development server:

```powershell
cd crypto-orderbook\frontend
npm install
npm run dev
```

**First time only:** `npm install` downloads dependencies (this takes 1-2 minutes).

**Expected output:**
```
VITE v4.x.x  ready in xxx ms

➜  Local:   http://localhost:5173/
```

---

## Step 5: Open the App

1. Open your web browser (Chrome, Firefox, Edge, etc.)
2. Go to: **http://localhost:5173**
3. You should see the crypto orderbook with live data from multiple exchanges

---

## Troubleshooting

### "go: command not found"
- Go is not installed or not in your PATH
- **Solution**: Restart your computer after installing Go

### "npm: command not found"
- Node.js is not installed or not in your PATH
- **Solution**: Restart your computer after installing Node.js

### Port 8086 already in use (Backend error)
- Another program is using the WebSocket port
- **Solution**: Either:
  - Kill the program using port 8086
  - Change the port in `cmd/main.go` and `frontend/src/hooks/useWebSocket.ts`

### Port 5173 already in use (Frontend error)
- Another Vite app is running on that port
- **Solution**: Either:
  - Kill the other process
  - Vite will automatically try the next port (5174, 5175, etc.)

### Frontend shows "Connecting..." but never connects
- The backend might not be running
- **Solution**: Make sure the backend PowerShell window is still open and showing "WebSocket server listening"

### "npm install" is very slow
- Normal for first time (1-2 minutes)
- **Solution**: Be patient, or check your internet connection

---

## What Each Part Does

### Backend (`go run .\cmd\main.go`)
- Connects to 8 crypto exchanges: Binance, Bybit, Kraken, OKX, Coinbase, BingX, and Asterdex
- Maintains live orderbooks (buy/sell orders)
- Sends updates to the frontend via WebSocket at `ws://localhost:8086/ws`

### Frontend (`npm run dev`)
- React + Vite web application
- Shows live orderbooks and statistics
- Displays charts and liquidity data
- Runs on `http://localhost:5173`

---

## Normal Workflow

Every time you want to run the project:

**Terminal 1 (Backend):**
```powershell
cd crypto-orderbook
go run .\cmd\main.go
```

**Terminal 2 (Frontend):**
```powershell
cd crypto-orderbook\frontend
npm run dev
```

Then open http://localhost:5173 in your browser.

---

## Stopping the App

- **Backend**: Press `Ctrl+C` in the first PowerShell window
- **Frontend**: Press `Ctrl+C` in the second PowerShell window
- Then close the PowerShell windows

---

## Next Steps (Optional)

### Build Production Binaries

If you want to run the app without PowerShell:

```powershell
# Backend
go build -o crypto-orderbook.exe .\cmd
.\crypto-orderbook.exe

# Frontend (in a new terminal)
cd frontend
npm run build
npm run preview
```

### Change WebSocket Port

If port 8086 is taken:
1. Edit `cmd/main.go` and change the port
2. Edit `frontend/src/hooks/useWebSocket.ts` and change the URL

---

## Questions or Issues?

If something doesn't work:
1. **Check the terminal for error messages** - Read them carefully
2. **Restart your computer** - Fixes PATH issues
3. **Check prerequisites are installed** - Run `go version`, `node --version`, `git --version`
4. **Make sure both backend and frontend are running** - You need two PowerShell windows

---

## Summary

| What | Command | Window | Keep Open? |
|------|---------|--------|-----------|
| Backend | `go run .\cmd\main.go` | PowerShell 1 | Yes |
| Frontend Install | `npm install` | PowerShell 2 | No |
| Frontend Run | `npm run dev` | PowerShell 2 | Yes |
| Open App | http://localhost:5173 | Web Browser | Yes |

Good luck! 🚀
