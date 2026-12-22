const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('roomieAPI', {
  isElectron: true,
  loadState: () => ipcRenderer.invoke('roomie:load-state'),
  saveState: (data) => ipcRenderer.invoke('roomie:save-state', data),
  minimize: () => ipcRenderer.invoke('roomie:win-minimize'),
  toggleMaximize: () => ipcRenderer.invoke('roomie:win-maximize'),
  close: () => ipcRenderer.invoke('roomie:win-close'),
  togglePin: (forceValue) => ipcRenderer.invoke('roomie:toggle-pin', forceValue),
  toggleMini: () => ipcRenderer.invoke('roomie:toggle-mini'),
  notify: (title, body, silent = false) => ipcRenderer.invoke('roomie:notify', { title, body, silent }),
  onWindowBlur: (cb) => ipcRenderer.on('roomie:window-blur', () => cb()),
  onWindowFocus: (cb) => ipcRenderer.on('roomie:window-focus', () => cb())
});
