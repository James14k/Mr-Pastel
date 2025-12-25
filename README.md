# 🍰 Mr. Pastel - Aplicación Móvil Android

## 📋 Descripción del Proyecto

**Mr. Pastel** es una aplicación móvil Android desarrollada en Kotlin que permite a los usuarios explorar, seleccionar y comprar productos de pastelería. La aplicación ofrece una experiencia completa de e-commerce con funcionalidades de autenticación, catálogo de productos, gestión de carrito de compras, procesamiento de pedidos y seguimiento del historial de compras.

La aplicación se conecta con un backend desarrollado en Oracle APEX para gestionar la autenticación de usuarios, el catálogo de productos y el procesamiento de pedidos.

---

## 🛠️ Tecnologías y Herramientas

### Lenguaje y Framework Principal
- **Kotlin** 2.0.21
- **Android SDK** (compileSdk: 36, minSdk: 26, targetSdk: 36)
- **Java** 11

### Arquitectura y Patrones
- **Arquitectura MVVM** (Model-View-ViewModel)
- **Jetpack Compose** para la interfaz de usuario
- **Navigation Component** para la navegación entre pantallas
- **Repository Pattern** para la gestión de datos

### Librerías Principales

#### UI y Compose
- **Jetpack Compose** 2024.09.00
  - Material Design 3
  - Navigation Compose 2.9.5
  - Window Size Classes para diseño adaptable
  - Coil 2.6.0 para carga de imágenes

#### Persistencia de Datos
- **Room Database** 2.6.1
  - Persistencia local de pedidos, usuarios y productos
  - Soporte para operaciones asíncronas con Kotlin Coroutines

#### Networking
- **Retrofit** 2.11.0 para comunicación con API REST
- **OkHttp** 4.12.0 con logging interceptor
- **Gson** 2.11.0 para serialización/deserialización JSON

#### Arquitectura y Estado
- **ViewModel** con Lifecycle
- **LiveData** y **StateFlow** para gestión de estado reactivo
- **Kotlin Coroutines** para operaciones asíncronas

#### Seguridad
- **BCrypt** (jbcrypt 0.4) para hash de contraseñas

#### Testing
- **JUnit** 4.13.2 para pruebas unitarias
- **Espresso** 3.7.0 para pruebas de UI
- **Compose UI Testing** para pruebas de componentes Compose
- **MockK** 1.13.8 para mocking en pruebas Android

### Herramientas de Desarrollo
- **Android Studio** (recomendado)
- **Gradle** 8.13.1
- **KSP** (Kotlin Symbol Processing) para generación de código Room

---

## 📱 Funcionalidades Principales

### 1. Autenticación y Gestión de Usuarios
- **Inicio de Sesión**: Autenticación segura con validación de credenciales
- **Registro de Usuarios**: Creación de nuevas cuentas con validación de datos
- **Gestión de Perfil**: 
  - Visualización y edición de datos personales
  - Actualización de foto de perfil
  - Modificación de información de contacto

### 2. Catálogo de Productos
- **Visualización de Productos**: Listado completo de productos disponibles
- **Detalle de Producto**: 
  - Información detallada de cada producto
  - Imágenes de alta calidad
  - Precios y descripciones
  - Categorización de productos
- **Búsqueda y Filtrado**: Navegación intuitiva por categorías

### 3. Carrito de Compras
- **Agregar Productos**: Añadir productos al carrito desde el catálogo
- **Gestión de Cantidades**: Modificar cantidades de productos en el carrito
- **Cálculo de Totales**: Cálculo automático de precios y totales
- **Persistencia Local**: El carrito se mantiene en la base de datos local

### 4. Procesamiento de Pedidos
- **Checkout**: Proceso de compra completo
- **Procesamiento de Pago**: Pantalla de procesamiento de transacciones
- **Comprobante de Pago**: Generación y visualización de comprobantes
- **Confirmación de Pedidos**: Notificaciones de confirmación

### 5. Historial de Pedidos
- **Visualización de Pedidos**: Listado completo del historial de compras
- **Detalles de Pedidos**: Información detallada de cada pedido realizado
- **Estados de Pedido**: Seguimiento del estado de cada pedido

### 6. Experiencia de Usuario
- **Pantalla de Inicio (Splash Screen)**: Pantalla de bienvenida
- **Navegación Intuitiva**: Sistema de navegación fluido entre pantallas
- **Diseño Responsive**: Adaptación a diferentes tamaños de pantalla
- **Tema Personalizado**: Diseño consistente con Material Design 3

---

## 🏗️ Arquitectura del Proyecto

### Estructura de Directorios

```
app/src/main/java/com/grupo3/misterpastel/
├── MainActivity.kt                 # Actividad principal
├── MrPastelApp.kt                  # Clase Application con configuración de Coil
│
├── model/                          # Modelos de datos
│   ├── Carrito.kt
│   ├── CarritoItem.kt
│   ├── Categoria.kt
│   ├── ComprobantePago.kt
│   ├── EstadoPedido.kt
│   ├── Pedido.kt
│   ├── Producto.kt
│   └── Usuario.kt
│
├── navigation/                     # Navegación
│   └── AppNavigation.kt            # Configuración de rutas y navegación
│
├── repository/                     # Capa de repositorio
│   ├── CarritoRepository.kt        # Lógica de negocio del carrito
│   ├── PedidoRepository.kt         # Gestión de pedidos
│   ├── ProductoRepository.kt       # Gestión de productos
│   ├── UsuarioRepository.kt        # Gestión de usuarios
│   ├── NotificationHelper.kt       # Notificaciones
│   │
│   ├── local/                      # Base de datos local (Room)
│   │   ├── AppDatabase.kt          # Base de datos principal
│   │   ├── PedidoDao.kt            # DAO para pedidos
│   │   ├── PedidoEntity.kt          # Entidad de pedidos
│   │   ├── ProductoDao.kt           # DAO para productos
│   │   ├── ProductoEntity.kt        # Entidad de productos
│   │   ├── UsuarioDao.kt            # DAO para usuarios
│   │   └── UsuarioEntity.kt         # Entidad de usuarios
│   │
│   └── remote/                     # Comunicación con API
│       ├── ApiService.kt            # Interfaz Retrofit
│       ├── RetrofitInstance.kt      # Configuración de Retrofit
│       ├── ProductoRemoteDataSource.kt
│       ├── ProductoResponse.kt
│       └── dto/                     # Data Transfer Objects
│           ├── LoginRequestDto.kt
│           ├── RegistroRequestDto.kt
│           ├── UsuarioResponseDto.kt
│           ├── UpdateUsuarioRequestDto.kt
│           └── OkResponseDto.kt
│
├── ui/                             # Interfaz de usuario
│   ├── components/                 # Componentes reutilizables
│   │   └── ProductoCard.kt         # Tarjeta de producto
│   │
│   ├── screens/                    # Pantallas principales
│   │   ├── SplashScreen.kt         # Pantalla de inicio
│   │   ├── HomeScreen.kt           # Pantalla principal (sin sesión)
│   │   ├── HomeSesionIniciada.kt   # Pantalla principal (con sesión)
│   │   ├── LoginScreen.kt          # Inicio de sesión
│   │   ├── RegistroScreen.kt       # Registro de usuario
│   │   ├── DetalleProductoScreen.kt # Detalle de producto
│   │   ├── CarritoScreen.kt        # Carrito de compras
│   │   ├── PedidoScreen.kt         # Historial de pedidos
│   │   ├── PerfilUsuarioScreen.kt   # Perfil de usuario
│   │   ├── PagoProcesandoScreen.kt # Procesamiento de pago
│   │   └── ComprobantePagoScreen.kt # Comprobante de pago
│   │
│   └── theme/                      # Tema de la aplicación
│       ├── Color.kt                # Paleta de colores
│       ├── Theme.kt                 # Configuración del tema
│       └── Type.kt                  # Tipografía
│
└── viewmodel/                      # ViewModels (lógica de presentación)
    ├── AutenticarViewModel.kt
    ├── CarritoViewModel.kt
    ├── CatalogoViewModel.kt
    ├── LoginViewModel.kt
    ├── PagoViewModel.kt
    ├── PedidoViewModel.kt
    ├── PerfilViewModel.kt
    ├── RegistroViewModel.kt
    └── SessionViewModel.kt
```

### Flujo de Datos

1. **UI Layer (Compose Screens)**: Pantallas que muestran la interfaz de usuario
2. **ViewModel Layer**: Gestiona el estado de la UI y coordina con los repositorios
3. **Repository Layer**: Abstrae el origen de datos (local o remoto)
4. **Data Sources**:
   - **Remote**: API REST mediante Retrofit
   - **Local**: Room Database para persistencia offline

---

## 🗄️ Base de Datos Local (Room)

La aplicación utiliza Room Database para almacenar datos localmente y permitir funcionalidad offline.

### Entidades

#### PedidoEntity
- Almacena el historial de pedidos realizados por el usuario
- Incluye información de productos, cantidades, precios y estados

#### UsuarioEntity
- Almacena información de usuarios y sesiones
- Permite persistencia de datos de usuario para acceso rápido

#### ProductoEntity
- Catálogo persistente de productos
- Permite acceso offline al catálogo de productos

### Configuración
- **Versión de Base de Datos**: 5
- **Nombre de Base de Datos**: `mrpastel_db`
- **Migraciones**: Actualmente usa `fallbackToDestructiveMigration()` para desarrollo
  - ⚠️ **Nota**: En producción debería implementarse migraciones explícitas

---

## 🌐 API y Endpoints

### Base URL
```
https://g382daee58087c5-mrpastelreact.adb.sa-santiago-1.oraclecloudapps.com/ords/mr_pastel/api/
```

### Endpoints Disponibles

#### Autenticación
- `POST /api/auth/login`
  - Autenticación de usuarios existentes
  - Body: `LoginRequestDto` (email, password)
  - Response: `UsuarioResponseDto`

- `POST /api/auth/register`
  - Registro de nuevos usuarios
  - Body: `RegistroRequestDto` (nombre, email, password, etc.)
  - Response: `UsuarioResponseDto`

#### Usuarios
- `PUT /api/usuarios/{id}`
  - Actualización de perfil de usuario
  - Body: `UpdateUsuarioRequestDto`
  - Response: `UsuarioResponseDto`

#### Productos
- `GET /api/productos`
  - Obtener listado completo de productos
  - Response: Lista de `ProductoResponse`

#### Pedidos
- `POST /api/pedidos`
  - Crear un nuevo pedido
  - Body: Datos del pedido (productos, usuario, etc.)
  - Response: Confirmación del pedido

- `GET /api/pedidos/usuario/{id}`
  - Obtener pedidos de un usuario específico
  - Response: Lista de pedidos del usuario

### Configuración de Red
- **Timeout de Conexión**: 30 segundos
- **Timeout de Lectura**: 30 segundos
- **Logging**: Habilitado para desarrollo (nivel BODY)

---

## 🚀 Instalación y Configuración

### Requisitos Previos
- **Android Studio** Hedgehog o superior
- **JDK** 11 o superior
- **Android SDK** con API Level 26 o superior
- **Gradle** 8.13.1 o superior
- Dispositivo Android físico o emulador con Android 8.0 (API 26) o superior

### Pasos de Instalación

1. **Clonar el Repositorio**
   ```bash
   git clone <repository-url>
   cd Mobile_Mr_Pastel
   ```

2. **Abrir en Android Studio**
   - Abrir Android Studio
   - Seleccionar "Open an existing project"
   - Navegar a la carpeta del proyecto y seleccionarla

3. **Sincronizar Gradle**
   - Android Studio sincronizará automáticamente las dependencias
   - Si no lo hace automáticamente, hacer clic en "Sync Project with Gradle Files"

4. **Configurar Keystore (Opcional para Release)**
   - El proyecto está configurado para usar un keystore en `app/mi-keystore.jks`
   - Para builds de release, asegúrate de tener el archivo keystore configurado
   - Las credenciales están en `app/build.gradle.kts` (líneas 35-37)

5. **Ejecutar la Aplicación**
   - Conectar un dispositivo Android o iniciar un emulador
   - Hacer clic en "Run" o presionar `Shift + F10`
   - Seleccionar el dispositivo/emulador y hacer clic en "OK"

### Configuración Adicional

#### Variables de Entorno (Opcional)
Si necesitas configurar variables específicas, puedes crear un archivo `local.properties` en la raíz del proyecto con:
```properties
# Ejemplo de local.properties
sdk.dir=/path/to/android/sdk
```

---

## 🧪 Testing

El proyecto incluye una suite completa de pruebas:

### Pruebas Unitarias (`test/`)
- Ubicación: `app/src/test/java/com/grupo3/misterpastel/`
- Ejemplos:
  - `CarritoViewModelTest.kt`: Pruebas del ViewModel del carrito
  - `ExampleUnitTest.kt`: Pruebas unitarias de ejemplo

### Pruebas de UI (`androidTest/`)
- Ubicación: `app/src/androidTest/java/com/grupo3/misterpastel/`
- Ejemplos:
  - `HomeSesionIniciadaTest.kt`: Pruebas de la pantalla principal
  - `PedidoDaoTest.kt`: Pruebas del DAO de pedidos
  - `TestNavHost.kt`: Pruebas de navegación

### Ejecutar Pruebas

#### Pruebas Unitarias
```bash
./gradlew test
```

#### Pruebas de UI
```bash
./gradlew connectedAndroidTest
```

#### Todas las Pruebas
```bash
./gradlew test connectedAndroidTest
```

### Configuración de Testing
- **JUnit 4** para pruebas unitarias
- **Espresso** y **Compose UI Testing** para pruebas de UI
- **MockK** para mocking en pruebas Android
- Animaciones deshabilitadas en pruebas para mejor rendimiento

---

## 📦 Build y Distribución

### Build Types

#### Debug
- Minificación deshabilitada
- Logging habilitado
- Firma con debug keystore

#### Release
- Minificación configurada (actualmente deshabilitada)
- ProGuard rules en `app/proguard-rules.pro`
- Firma con release keystore (`mi-keystore.jks`)

### Generar APK

#### Debug APK
```bash
./gradlew assembleDebug
```
El APK se generará en: `app/build/outputs/apk/debug/app-debug.apk`

#### Release APK
```bash
./gradlew assembleRelease
```
El APK se generará en: `app/build/outputs/apk/release/app-release.apk`

### Generar AAB (Android App Bundle)
```bash
./gradlew bundleRelease
```
El AAB se generará en: `app/build/outputs/bundle/release/app-release.aab`

---

## 🎨 Características de Diseño

### Material Design 3
- Implementación completa de Material Design 3
- Tema claro y oscuro (configurable)
- Componentes modernos y accesibles

### Optimización de Imágenes
- **Coil** para carga eficiente de imágenes
- Cache en memoria (25% de RAM disponible)
- Cache en disco (50 MB)
- Animaciones suaves (crossfade)

### Responsive Design
- Soporte para diferentes tamaños de pantalla
- Window Size Classes para diseño adaptable
- Optimizado para tablets y teléfonos

---

## 🔒 Seguridad

### Implementaciones de Seguridad
- **BCrypt** para hash de contraseñas
- Contraseñas nunca almacenadas en texto plano
- Comunicación HTTPS con el backend
- Validación de datos en cliente y servidor

### Permisos Requeridos
- `INTERNET`: Para comunicación con la API
- No se requieren permisos adicionales sensibles

---

## 📊 Estadísticas del Proyecto

- **Lenguaje Principal**: Kotlin
- **Líneas de Código**: ~5000+ líneas (estimado)
- **Pantallas**: 11 pantallas principales
- **ViewModels**: 9 ViewModels
- **Modelos de Datos**: 8 modelos principales
- **Repositorios**: 4 repositorios principales
- **Entidades de Base de Datos**: 3 entidades Room

---

## 🐛 Solución de Problemas Comunes

### Error de Sincronización de Gradle
- Verificar conexión a internet
- Limpiar proyecto: `./gradlew clean`
- Invalidar cachés en Android Studio: File → Invalidate Caches / Restart

### Error de Conexión con la API
- Verificar que el dispositivo/emulador tenga conexión a internet
- Verificar que la URL base de la API sea accesible
- Revisar los logs de OkHttp en Logcat

### Error de Base de Datos
- Si cambias el esquema de la base de datos, incrementa la versión en `AppDatabase.kt`
- La aplicación usa `fallbackToDestructiveMigration()` en desarrollo, lo que borrará datos al cambiar el esquema

### Problemas con Imágenes
- Verificar permisos de internet
- Revisar logs de Coil en Logcat
- Limpiar caché de imágenes si es necesario

---

## 📝 Notas de Desarrollo

### Convenciones de Código
- Nombres de clases en PascalCase
- Nombres de funciones y variables en camelCase
- Constantes en UPPER_SNAKE_CASE
- Paquetes en minúsculas

### Próximas Mejoras Sugeridas
- Implementar migraciones explícitas de Room Database
- Agregar más pruebas unitarias y de integración
- Implementar caché más robusto para productos
- Agregar funcionalidad de búsqueda avanzada
- Implementar notificaciones push
- Agregar soporte para múltiples idiomas

---

## 👥 Equipo de Desarrollo

- **Hawk Durant**
- **Felipe Hernandez**

---

## 📄 Licencia

Este proyecto es propiedad de los desarrolladores mencionados anteriormente.

---

## 🔗 Enlaces Relacionados

- **Backend API**: Oracle APEX Workspace
  - URL: `https://g382daee58087c5-mrpastelreact.adb.sa-santiago-1.oraclecloudapps.com/ords/r/apex/workspace/home`

---

## 📞 Soporte

Para reportar problemas o sugerencias, por favor contacta al equipo de desarrollo.
hawkdurant.jed@gmail.com

---

**Última actualización**: Diciembre 2024  
**Versión de la Aplicación**: 1.0  
**Versión del Código**: 1
