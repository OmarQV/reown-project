# 🔗 Reown AppKit + Wagmi Demo

Una aplicación React moderna que demuestra la integración completa de **Reown AppKit** (anteriormente WalletConnect) con **Wagmi** para interacciones Web3. Construida con Vite, TypeScript y React 19.

## ✨ Características

- 🦄 **Conexión de Wallets Multi-Chain**: Soporte para múltiples wallets y redes blockchain
- 💰 **Gestión de Balance**: Consulta de saldos en tiempo real
- 📝 **Firma de Mensajes**: Implementación de firma digital de mensajes
- 🚀 **Transacciones**: Envío y seguimiento de transacciones en blockchain
- 📱 **Responsive**: Interfaz adaptable a dispositivos móviles y escritorio
- ⚡ **Desarrollo Rápido**: Hot reload con Vite
- 🎨 **Tema Personalizable**: Configuración de temas y variables CSS

## 🛠️ Stack Tecnológico

- **Frontend**: React 19, TypeScript, Vite
- **Web3**: Reown AppKit v1.8.2, Wagmi v2.17.1, Viem v2.34.0
- **Estado**: TanStack Query v5
- **Estilo**: CSS personalizado
- **Linting**: ESLint v9

## 🚀 Inicio Rápido

### Prerrequisitos

- Node.js 18+ 
- Gestor de paquetes: npm (incluido con Node.js), pnpm o yarn

### Instalación

1. **Configura tu proyecto en Reown Dashboard**
   ```bash
   # Visita https://dashboard.reown.com
   # Crea un nuevo proyecto y copia tu Project ID
   ```

2. **Clona y configura el proyecto**
   ```bash
   git clone <tu-repo>
   cd reown-project
   ```

3. **Configura las variables de entorno**
   ```bash
   # Renombra .env.example a .env
   cp .env.example .env
   
   # Edita .env y agrega tu Project ID
   VITE_PROJECT_ID=tu_project_id_aqui
   ```

4. **Instala dependencias**
   ```bash
   # Con npm (recomendado para este proyecto)
   npm install
   
   # O con pnpm (más rápido)
   pnpm install
   
   # O con yarn
   yarn install
   ```

5. **Inicia el servidor de desarrollo**
   ```bash
   # Con npm
   npm run dev
   
   # Con pnpm
   pnpm run dev
   
   # Con yarn
   yarn dev
   ```

6. **¡Listo!** Abre http://localhost:5173 en tu navegador

## 🎯 Funcionalidades Disponibles

### 🔌 Conexión de Wallet
- Conecta/desconecta wallets compatibles
- Cambio de red automático
- Soporte multi-chain

### 💸 Transacciones
- Envío de transacciones de prueba
- Estimación de gas
- Seguimiento de hash de transacción

### ✍️ Firma Digital
- Firma de mensajes personalizados
- Verificación de firmas
- Integración con wallets

### 📊 Consultas de Balance
- Balance en tiempo real
- Actualización automática
- Soporte multi-token

## 📁 Estructura del Proyecto

```
src/
├── components/
│   ├── ActionButtonList.tsx          # Botones de acciones Web3
│   ├── InfoList.tsx                  # Información de estado
│   └── SmartContractActionButtonList.tsx # Interacciones con contratos
├── config/
│   └── index.tsx                     # Configuración de redes y AppKit
├── App.tsx                           # Componente principal
└── main.tsx                          # Punto de entrada
```

## ⚙️ Scripts Disponibles

```bash
# Desarrollo
npm run dev          # Inicia servidor de desarrollo
# pnpm run dev        # Con pnpm
# yarn dev            # Con yarn

# Construcción
npm run build        # Construye para producción
npm run preview      # Previsualiza build de producción

# Calidad de código
npm run lint         # Ejecuta ESLint
```

## 🌐 Redes Soportadas

El proyecto está configurado para soportar múltiples redes blockchain. Consulta `src/config/index.tsx` para ver las redes disponibles y agregar nuevas.

## 📝 Configuración Avanzada

### Personalización del Tema

```typescript
const generalConfig = {
  projectId,
  networks,
  metadata,
  themeMode: 'light' as const,
  themeVariables: {
    '--w3m-accent': '#000000', // Color de acento personalizado
  }
}
```

### Agregar Nuevas Redes

1. Edita `src/config/index.tsx`
2. Agrega la configuración de la nueva red
3. Reinicia el servidor de desarrollo

## 🐛 Solución de Problemas

### Error de Project ID
- Verifica que `VITE_PROJECT_ID` esté configurado en `.env`
- Asegúrate de que el Project ID sea válido desde Reown Dashboard

### Problemas de Conexión
- Verifica que tu wallet esté en la red correcta
- Limpia el cache del navegador si experimentas problemas

### Build Errors
- Ejecuta `npm run lint` para identificar problemas
- Verifica que todas las dependencias estén instaladas

## 📚 Recursos Útiles

- 📖 [Documentación de Reown](https://docs.reown.com)
- ⚡ [Guía de Vite](https://vitejs.dev/guide/)
- 🔗 [Documentación de Wagmi](https://wagmi.sh)
- 🌟 [React 19 Docs](https://react.dev)
- 🎨 [AppKit Themes](https://docs.reown.com/appkit/react/theming)

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más detalles.

---

**¿Necesitas ayuda?** Abre un issue o consulta la [documentación oficial de Reown](https://docs.reown.com)
