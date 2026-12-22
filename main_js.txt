const { app, BrowserWindow, ipcMain, Notification, screen } = require('electron');
const path = require('path');
const fs = require('fs');

const STATE_FILE = () => path.join(app.getPath('userData'), 'roomie-state.json');

const FULL_SIZE = { width: 1020, height: 680 };
const MINI_SIZE = { width: 460, height: 340 };

let mainWindow = null;
let isAlwaysOnTop = false;
let isMiniMode = false;

function readStateFromDisk() {
  try {
    const file = STATE_FILE();
    if (!fs.existsSync(file)) return null;
    return JSON.parse(fs.readFileSync(file, 'utf8'));
  } catch (err) {
    console.error('Failed to read roomie state:', err);
    return null;
  }
}

function writeStateToDisk(data) {
  try {
    const file = STATE_FILE();
    fs.mkdirSync(path.dirname(file), { recursive: true });
    fs.writeFileSync(file, JSON.stringify(data, null, 2), 'utf8');
    return true;
  } catch (err) {
    console.error('Failed to save roomie state:', err);
    return false;
  }
}

function createWindow() {
  mainWindow = new BrowserWindow({
    width: FULL_SIZE.width,
    height: FULL_SIZE.height,
    minWidth: 420,
    minHeight: 320,
    frame: false,
    backgroundColor: '#161814',
    title: 'Roomie — هم‌اتاقی تمرکز',
    icon: path.join(__dirname, 'build', 'icon.png'),
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false,
      sandbox: false
    }
  });

  mainWindow.loadFile(path.join(__dirname, 'src', 'index.html'));

  // Forward OS-level window blur/focus to renderer for gentle distraction tracking
  mainWindow.on('blur', () => {
    if (mainWindow && !mainWindow.isDestroyed()) {
      mainWindow.webContents.send('roomie:window-blur');
    }
  });
  mainWindow.on('focus', () => {
    if (mainWindow && !mainWindow.isDestroyed()) {
      mainWindow.webContents.send('roomie:window-focus');
    }
  });
  mainWindow.on('closed', () => {
    mainWindow = null;
  });
}

// IPC Handlers
ipcMain.handle('roomie:load-state', () => readStateFromDisk());
ipcMain.handle('roomie:save-state', (_event, data) => writeStateToDisk(data));

ipcMain.handle('roomie:win-minimize', () => {
  if (mainWindow) mainWindow.minimize();
});

ipcMain.handle('roomie:win-maximize', () => {
  if (!mainWindow) return false;
  if (mainWindow.isMaximized()) {
    mainWindow.unmaximize();
    return false;
  }
  mainWindow.maximize();
  return true;
});

ipcMain.handle('roomie:win-close', () => {
  if (mainWindow) mainWindow.close();
});

ipcMain.handle('roomie:toggle-pin', (_event, forceValue) => {
  if (!mainWindow) return false;
  isAlwaysOnTop = typeof forceValue === 'boolean' ? forceValue : !isAlwaysOnTop;
  mainWindow.setAlwaysOnTop(isAlwaysOnTop, 'floating');
  return isAlwaysOnTop;
});

ipcMain.handle('roomie:toggle-mini', () => {
  if (!mainWindow) return false;
  isMiniMode = !isMiniMode;
  if (mainWindow.isMaximized()) mainWindow.unmaximize();
  if (isMiniMode) {
    const { workArea } = screen.getPrimaryDisplay();
    mainWindow.setSize(MINI_SIZE.width, MINI_SIZE.height, true);
    mainWindow.setPosition(
      Math.max(workArea.x, workArea.x + workArea.width - MINI_SIZE.width - 24),
      Math.max(workArea.y, workArea.y + workArea.height - MINI_SIZE.height - 24),
      true
    );
    isAlwaysOnTop = true;
    mainWindow.setAlwaysOnTop(true, 'floating');
  } else {
    mainWindow.setSize(FULL_SIZE.width, FULL_SIZE.height, true);
    mainWindow.center();
  }
  return { mini: isMiniMode, pinned: isAlwaysOnTop };
});

ipcMain.handle('roomie:notify', (_event, payload) => {
  try {
    if (!Notification.isSupported()) return false;
    const notif = new Notification({
      title: payload?.title || 'Roomie',
      body: payload?.body || '',
      icon: path.join(__dirname, 'build', 'icon.png'),
      silent: Boolean(payload?.silent)
    });
    notif.on('click', () => {
      if (mainWindow) {
        if (mainWindow.isMinimized()) mainWindow.restore();
        mainWindow.focus();
      }
    });
    notif.show();
    return true;
  } catch (err) {
    console.error('Notification error:', err);
    return false;
  }
});

app.whenReady().then(() => {
  if (process.platform === 'win32') {
    app.setAppUserModelId('com.mahyar.roomie');
  }
  createWindow();
  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) createWindow();
  });
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});
