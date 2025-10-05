# Plantilla Electron con TypeScript

Esta es una plantilla minimalista para desarrollar aplicaciones de escritorio con Electron y TypeScript, configurada para ofrecer un punto de partida sólido para tus proyectos.

## Características

- ⚡ **Electron 38**: Framework para crear aplicaciones de escritorio multiplataforma
- 🔷 **TypeScript**: Soporte completo con configuración estricta para mejor calidad de código
- 📦 **CommonJS**: Sistema de módulos estándar para Node.js y Electron
- 🔌 **IPC**: Comunicación entre procesos principal y de renderizado
- 🔒 **Seguridad**: Configuración segura con aislamiento de contexto y sin integración directa de Node

## Requisitos previos

- Node.js (versión 18 o superior)
- npm o yarn

## Instalación

```bash
# Clonar el repositorio
git clone [URL_DEL_REPOSITORIO]
cd template-electron-ts

# Instalar dependencias
npm install
```

## Scripts disponibles

```bash
# Compilar TypeScript
npm run build

# Ejecutar la aplicación
npm start

# Compilar en modo desarrollo (con watch)
npm run dev

# Limpiar archivos compilados
npm run clean

# Reconstruir (limpiar y compilar)
npm run rebuild

# Empaquetar la aplicación
npm run package
```

## Estructura del proyecto

```
template-electron-ts/
├── dist/               # Archivos compilados
├── src/                # Código fuente
│   ├── renderer/       # Código del proceso de renderizado
│   └── preload/        # Scripts de precarga
├── main.ts             # Punto de entrada principal
├── index.html          # Página HTML principal
├── tsconfig.json       # Configuración de TypeScript
├── .eslintrc.json      # Configuración de ESLint
└── package.json        # Dependencias y scripts
```

## Desarrollo

### Proceso principal (main.ts)

El archivo `main.ts` es el punto de entrada de la aplicación Electron. Gestiona el ciclo de vida de la aplicación y crea las ventanas del navegador:

```typescript
const { app, BrowserWindow, ipcMain } = require('electron');
const path = require('path');

function createWindow() {
    const mainWindow = new BrowserWindow({
        width: 900,
        height: 700,
        webPreferences: {
            nodeIntegration: false,
            contextIsolation: true,
            preload: path.join(__dirname, 'src/preload/preload.js')
        }
    });

    mainWindow.loadFile(path.join(__dirname, '../index.html'));
}
```

### Proceso de precarga (preload.ts)

El script de precarga actúa como puente entre el proceso de renderizado y el proceso principal. Expone APIs específicas al proceso de renderizado de manera segura:

```typescript
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('electronAPI', {
  sendMessage: (channel, data) => {
    // Lista blanca de canales permitidos
    if (validChannels.includes(channel)) {
      ipcRenderer.send(channel, data);
    }
  },
  // Más métodos...
});
```

### Proceso de renderizado (renderer.ts)

El código del proceso de renderizado se ejecuta en el contexto del navegador y puede acceder a las APIs expuestas por el script de precarga:

```typescript
window.electronAPI.sendMessage('toMain', 'Hola desde el renderizado');
```

### Comunicación IPC

La plantilla incluye ejemplos de comunicación entre procesos:

1. **Envío de mensajes**: Desde el renderizado al proceso principal
2. **Recepción de mensajes**: Desde el principal al proceso de renderizado
3. **Invocación de métodos**: Llamadas asíncronas con respuesta

## Mejores prácticas

- Mantén separados los procesos principal y de renderizado
- Usa IPC (comunicación entre procesos) para la comunicación segura
- Sigue los principios de seguridad de Electron con listas blancas de canales
- Aprovecha TypeScript para un código más robusto
- Utiliza el aislamiento de contexto para mayor seguridad

## Licencia

MIT# template-electron-ts
