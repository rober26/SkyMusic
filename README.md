# skyMusic

skyMusic es una plataforma de streaming y gestión musical privada. Diseñada para ser una alternativa a los servicios comerciales.

## Stack Tecnológico

### Backend
* **Framework:** [FastAPI](https://fastapi.tiangolo.com/)
* **Base de Datos:** [PostgreSQL](https://www.postgresql.org/)
* **Validación:** [Pydantic](https://docs.pydantic.dev/)
* **Almacenamiento:** [MinIO](https://min.io/) 
* **Procesamiento:** [FFmpeg](https://ffmpeg.org/) 

### Frontend
* **Framework:** [React Native](https://reactnative.dev/) + [Expo](https://expo.dev/).
* **Estilos:** [NativeWind](https://www.nativewind.dev/) (Tailwind CSS).
* **Audio:** [react-native-track-player](https://react-native-track-player.js.org/).
* **Descargas:** [expo-file-system](https://docs.expo.dev/versions/latest/sdk/file-system/).

## 📂Estructura del Proyecto
```text
skyMusic/
├── backend/          # API y lógica de procesamiento
├── frontend/         # App móvil (iOS/Android)
└── docker-compose.yml # Orquestador de servicios (Postgres, MinIO, API)