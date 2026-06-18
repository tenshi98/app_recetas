# 🍲 Aplicación de Recetas de Cocina

Bienvenido a la **Aplicación de Recetas de Cocina**, una plataforma sencilla e intuitiva desarrollada en **Flutter** que te permite crear, buscar y gestionar tus recetas favoritas. ¡Guarda tus recetas, compártelas con amigos, y descubre nuevas ideas para cocinar!

## 📋 Tabla de Contenidos

- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Características](#-características)
- [Requisitos](#-requisitos)
- [Instalación](#-instalación)
- [Configuración](#-configuración)
- [Cómo ejecutar el proyecto](#-cómo-ejecutar-el-proyecto)
- [Ejemplos de uso](#-ejemplos-de-uso)
- [Estructura de carpetas](#-estructura-de-carpetas)
- [Explicación de módulos](#-explicación-de-módulos)
- [Solución de Problemas](#-solución-de-problemas)
- [Notas Adicionales](#-notas-adicionales)

## 🛠️ Tecnologías Utilizadas

La aplicación ha sido construida utilizando el ecosistema de Flutter y Dart, integrando las siguientes dependencias:

- **Flutter**: Framework multiplataforma para la interfaz de usuario.
- **Dart**: Lenguaje de programación principal.
- **Provider**: Gestión de estado eficiente y reactiva.
- **Share Plus**: Funcionalidad para compartir contenido con otras aplicaciones.
- **Path Provider**: Acceso a rutas del sistema de archivos del dispositivo.
- **Image Picker**: Selección de imágenes desde la galería o cámara.
- **UUID**: Generación de identificadores únicos universales para cada receta.

## ✨ Características

- **Gestión de Recetas**: Permite crear, editar y eliminar recetas personales.
- **Búsqueda Avanzada**: Filtra recetas por nombre o ingredientes específicos.
- **Soporte Multimedia**: Posibilidad de adjuntar imágenes a cada receta para una mejor experiencia visual.
- **Compartir**: Envía tus recetas favoritas a través de cualquier aplicación de mensajería instalada.
- **Interfaz Moderna**: Diseño limpio basado en Material Design con soporte para temas personalizados.

## 📋 Requisitos

Para ejecutar este proyecto, necesitas tener instalado:

- **Flutter SDK**: Versión `^3.5.3` o superior.
- **Dart SDK**: Incluido con Flutter.
- **IDE**: Visual Studio Code, Android Studio o IntelliJ IDEA.
- **Emulador o Dispositivo Físico**: Android, iOS, Web, macOS, Linux o Windows.

## 🚀 Instalación

Sigue estos pasos para configurar el proyecto en tu entorno local:

1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/tenshi98/app_recetas.git
   cd app_recetas
   ```

2. **Instalar dependencias**:
   ```bash
   flutter pub get
   ```

## ⚙️ Configuración

Asegúrate de que tu dispositivo de destino esté correctamente configurado:

- **Android**: Verifica que el SDK de Android esté instalado y que el emulador esté iniciado o el dispositivo físico esté conectado vía USB con la depuración activada.
- **iOS**: Requiere macOS y Xcode instalado. Ejecuta `pod install` dentro de la carpeta `ios/` si es necesario.
- **Web/Desktop**: Simplemente asegúrate de tener habilitado el soporte para el canal correspondiente (`flutter config --enable-web`, etc.).

## 🏃 Cómo ejecutar el proyecto

Una vez instalado y configurado, inicia la aplicación con el siguiente comando:

```bash
flutter run
```

Si tienes múltiples dispositivos conectados, puedes especificar uno:
```bash
flutter run -d <device_id>
```

## 💡 Ejemplos de uso

1. **Añadir una Receta**:
   - Haz clic en el botón de añadir (+).
   - Completa el nombre, ingredientes y pasos de preparación.
   - Selecciona una imagen desde tu galería.
   - Guarda la receta.
2. **Buscar una Receta**:
   - Utiliza la barra de búsqueda en la pantalla principal.
   - Escribe el nombre de la receta o un ingrediente (ej: "Chocolate") para filtrar la lista.
3. **Compartir**:
   - Abre el detalle de una receta.
   - Selecciona la opción "Compartir" para enviarla a un contacto.

## 📂 Estructura de carpetas

```text
app_recetas/
├── android/              # Configuración específica para Android
├── ios/                  # Configuración específica para iOS
├── lib/                  # Código fuente de la aplicación
│   ├── models/           # Modelos de datos (clases de entidad)
│   │   └── recipe.dart
│   ├── providers/        # Lógica de estado y gestión de datos
│   │   └── recipe_provider.dart
│   ├── screens/          # Pantallas principales de la UI
│   │   ├── add_recipe_screen.dart
│   │   └── recipes_list_screen.dart
│   ├── themes/           # Definiciones de colores y estilos
│   │   └── theme.dart
│   ├── widgets/          # Componentes de UI reutilizables
│   │   └── recipe_item.dart
│   └── main.dart         # Punto de entrada de la aplicación
├── linux/                # Configuración específica para Linux
├── macos/                # Configuración específica para macOS
├── test/                 # Pruebas unitarias y de widgets
├── web/                  # Configuración específica para Web
├── windows/              # Configuración específica para Windows
├── analysis_options.yaml # Reglas de linting y análisis de código
└── pubspec.yaml          # Dependencias y configuración del proyecto
```

## 📦 Explicación de módulos

- **`models/`**: Contiene la definición de la clase `Recipe`, que describe los atributos de una receta (ID, título, ingredientes, etc.).
- **`providers/`**: Implementa `RecipeProvider`, que actúa como la fuente de verdad para las recetas, permitiendo agregar, eliminar y buscar recetas notificando a la UI los cambios.
- **`screens/`**:
    - `RecipesListScreen`: Pantalla principal que muestra la lista de recetas y la funcionalidad de búsqueda.
    - `AddRecipeScreen`: Formulario interactivo para la creación de nuevas recetas.
- **`themes/`**: Centraliza la configuración visual (colores, tipografías) para mantener la consistencia en toda la aplicación.
- **`widgets/`**: Contiene `RecipeItem`, el componente visual que representa una receta individual dentro de la lista.

## 🛠️ Solución de Problemas

| Problema | Solución |
| :--- | :--- |
| Error de dependencias al iniciar | Ejecuta `flutter pub get` nuevamente. |
| Errores de compilación extraños | Ejecuta `flutter clean` seguido de `flutter pub get`. |
| El emulador no responde | Reinicia el emulador o intenta con un "Cold Boot". |
| Error de permisos de imagen (Android/iOS) | Verifica que hayas añadido los permisos necesarios en `AndroidManifest.xml` e `Info.plist`. |

## 📝 Notas Adicionales

- **Persistencia de datos**: Actualmente, los datos se manejan en memoria. Una futura actualización incluirá integración con SQLite o Firebase para persistencia permanente.
- **Soporte**: Este proyecto es educativo y sigue las mejores prácticas de arquitectura de Flutter utilizando Provider.
