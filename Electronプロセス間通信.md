XSS対策で`contextBridge`という手法を使用する。
### 運用方法
* `frontend/src/preload.ts`にAPIとして通信用メソッドのラッパーを実装する。  
  `ipcRenderer.hoge`を使いたくなったときに追加していく
```typescript
import { ipcRenderer, contextBridge } from 'electron';
 
contextBridge.exposeInMainWorld(
  'api', {
    send: (channel: string, ...args: any[]) => {
      ipcRenderer.send(channel, args);
    },
    on: (channel: string, listener: (event: Electron.IpcRendererEvent, ...args: any[]) => void) => {
      ipcRenderer.on(channel, listener)
    },
  }
);
```

* `frontend/src/@types/global.d.ts`に上のAPIの型定義を書く  
型は`ipcRenderer.on`などにマウスホバーして引数をコピペすると楽
```typescript
export default interface Api {
  send: (channel: string, ...args: any[]) => void;
  on: (channel: string, listener: (event: Electron.IpcRendererEvent, ...args: any[]) => void) => void;
}

declare global {
  interface Window {
    api: Api;
  }
}
```

* React側で使用する
```typescript
// 送信
window.api.send('async-message', 'ping');

// 受信
window.api.on('async-reply', (_e, arg) => {
  setState(arg);
});
```

* main.tsで待つ
```typescript
ipcMain.on('async-message', (e, arg) => {
  console.log(arg);
  e.reply('async-reply', 'pong!');
});
```