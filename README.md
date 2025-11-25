# CuidaPlus

CuidaPlus/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/cuidaplus/
│   │   │   │   │
│   │   │   │   ├── 📁 data/                    # CAPA DE DATOS
│   │   │   │   │   ├── 📁 model/               # Modelos de datos
│   │   │   │   │   │   ├── Especialista.kt
│   │   │   │   │   │   ├── Reserva.kt
│   │   │   │   │   │   ├── Mensaje.kt
│   │   │   │   │   │   ├── Usuario.kt
│   │   │   │   │   │   ├── Servicio.kt
│   │   │   │   │   │   └── Validaciones.kt
│   │   │   │   │   │
│   │   │   │   │   ├── 📁 local/               # Base de datos local
│   │   │   │   │   │   ├── CuidaPlusDatabase.kt
│   │   │   │   │   │   ├── EspecialistaDao.kt
│   │   │   │   │   │   ├── ReservaDao.kt
│   │   │   │   │   │   ├── MensajeDao.kt
│   │   │   │   │   │   └── Converters.kt
│   │   │   │   │   │
│   │   │   │   │   ├── 📁 api/                 # API REST
│   │   │   │   │   │   ├── CuidaPlusApiService.kt
│   │   │   │   │   │   └── RetrofitClient.kt
│   │   │   │   │   │
│   │   │   │   │   └── 📁 repository/          # Repositorios
│   │   │   │   │       └── CuidaPlusRepository.kt
│   │   │   │   │
│   │   │   │   ├── 📁 di/                      # DEPENDENCY INJECTION
│   │   │   │   │   ├── AppModule.kt
│   │   │   │   │   ├── DatabaseModule.kt
│   │   │   │   │   └── NetworkModule.kt
│   │   │   │   │
│   │   │   │   ├── 📁 ui/                      # INTERFAZ DE USUARIO
│   │   │   │   │   ├── 📁 theme/
│   │   │   │   │   │   ├── Color.kt
│   │   │   │   │   │   ├── Theme.kt
│   │   │   │   │   │   └── Type.kt
│   │   │   │   │   │
│   │   │   │   │   ├── 📁 components/          # Componentes reutilizables
│   │   │   │   │   │   ├── BottomNavBar.kt
│   │   │   │   │   │   ├── EspecialistaCard.kt
│   │   │   │   │   │   ├── ReservaCard.kt
│   │   │   │   │   │   └── LoadingDialog.kt
│   │   │   │   │   │
│   │   │   │   │   ├── 📁 screens/             # Pantallas principales
│   │   │   │   │   │   ├── HomeScreen.kt
│   │   │   │   │   │   ├── EspecialistasScreen.kt
│   │   │   │   │   │   ├── AgendaScreen.kt
│   │   │   │   │   │   ├── ReservasScreen.kt
│   │   │   │   │   │   ├── ChatScreen.kt
│   │   │   │   │   │   └── ServiciosScreen.kt
│   │   │   │   │   │
│   │   │   │   │   └── 📁 navigation/
│   │   │   │   │       └── NavGraph.kt
│   │   │   │   │
│   │   │   │   ├── 📁 viewmodel/               # VIEWMODELS
│   │   │   │   │   ├── EspecialistaViewModel.kt
│   │   │   │   │   ├── ReservaViewModel.kt
│   │   │   │   │   ├── ChatViewModel.kt
│   │   │   │   │   └── AgendaViewModel.kt
│   │   │   │   │
│   │   │   │   ├── 📁 utils/                   # UTILIDADES
│   │   │   │   │   ├── DateUtils.kt
│   │   │   │   │   ├── Constants.kt
│   │   │   │   │   └── NetworkResult.kt
│   │   │   │   │
│   │   │   │   ├── MainActivity.kt             # Actividad principal
│   │   │   │   └── CuidaPlusApplication.kt     # Clase Application
│   │   │   │
│   │   │   ├── res/
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   └── themes.xml
│   │   │   │   └── ...
│   │   │   │
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   └── test/                               # PRUEBAS UNITARIAS
│   │       └── java/com/cuidaplus/
│   │           ├── ReservaViewModelTest.kt
│   │           ├── ValidacionesTest.kt
│   │           └── RepositoryTest.kt
│   │
│   └── build.gradle.kts                        # Configuración del módulo
│
├── build.gradle.kts                            # Configuración del proyecto
├── settings.gradle.kts
└── gradle.properties
