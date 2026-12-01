# Gestor de Gastos — App Android (versión final)

Kotlin + XML, Volley, MPAndroidChart, SharedPreferences. Usa la **misma base de datos MySQL** que la página web, a través de la API PHP (`gestor-gastos/api/`).

## Cómo abrirla
1. Primero deja funcionando el servidor: copia `gestor-gastos` a `htdocs`, enciende Apache y MySQL, importa `database/gestor_gastos.sql` y `database/datos_demo.sql` (usuario `demo` / `demo1234`).
2. Android Studio (Koala o más nuevo, JDK 17) → **Open** → elige esta carpeta → espera el *Gradle Sync* (necesita internet; las gráficas se bajan de JitPack).
3. **Emulador:** no cambies nada, usa `http://10.0.2.2/gestor-gastos/api/`. **Celular real:** en el login toca **Configurar servidor** y escribe `http://IP-DE-TU-PC/gestor-gastos/api/` (misma red wifi).
4. Run ▶ e inicia sesión con `demo` / `demo1234` (o crea tu cuenta).

> `network_security_config.xml` permite `http` para pruebas locales. Si publicas el servidor, usa https y desactiva esa opción.

## Qué hace cada archivo (`app/src/main/java/com/gestorgastos/`)
| Paquete | Archivo | Función |
|---|---|---|
| activities | `SplashActivity` | Bienvenida; decide Login o Dashboard según haya sesión guardada. |
| | `LoginActivity` | Login con correo/usuario y contraseña; configurar dirección del servidor. |
| | `RegistroActivity` | Crear cuenta y entrar automáticamente. |
| | `MainActivity` | Barra superior, menú lateral (Navigation Drawer) y contenedor de Fragments. |
| fragments | `DashboardFragment` | Totales, alertas, gráfica, últimos movimientos y próximos pagos. |
| | `IngresosFragment`, `GastosFragment`, `RecurrentesFragment` | Lista + formulario para agregar/editar/eliminar. Recurrentes incluye "Marcar pagado". |
| | `CategoriasFragment` | Las 8 categorías con lo gastado en cada una. |
| | `CalendarioFragment` | Calendario; al tocar un día muestra ingresos, gastos, recurrentes y pagos pendientes. |
| | `ReportesFragment` | Historial mensual / anual. |
| | `GraficasFragment` | Barras, pastel, líneas y % de ahorro. |
| | `PerfilFragment` | Datos de la cuenta (correo solo lectura), cambiar contraseña, cerrar sesión. |
| adapters | `IngresoAdapter`, `GastoAdapter`, `RecurrenteAdapter`, `CategoriaAdapter`, `PeriodoAdapter`, `FilaAdapter` | Dibujan las listas (RecyclerView). |
| api | `ApiClient` | Envía las peticiones con Volley, añade el token y traduce errores; si hay 401 vuelve al login. |
| | `ApiService` | Una función por endpoint de la API. |
| models | `Modelos.kt` | Clases de datos (Ingreso, Gasto, Recurrente, Reporte...) que se construyen desde el JSON. |
| utils | `SessionManager` | Token, usuario y URL del servidor en SharedPreferences. |
| | `Formato`, `Dialogos`, `Constantes`, `Graficas` | Dinero y fechas, ventanas y selectores, listas fijas, configuración de MPAndroidChart. |

## Fase 2 (incluida en esta versión)
| Paquete | Archivo | Función |
|---|---|---|
| fragments | `TarjetasFragment` | **Mis Tarjetas**: banco, últimos 4 dígitos, color, y en crédito día de corte y de pago. |
| | `CalculadoraFragment` | Calculadora financiera sin internet: ahorro con interés compuesto, préstamo y meta de ahorro. |
| | `GastosFragment` (botón **Foto**) | Tomar foto con la cámara, elegir de la galería o ver el comprobante de un gasto. |
| adapters | `TarjetaAdapter` | Lista de tarjetas con su color y los días que faltan para corte y pago. |
| api | `MultipartRequest` | Sube la foto al servidor como formulario `multipart` (Volley no trae esto). |
| utils | `ImagenUtil` | Convierte cualquier imagen a JPG (máx. 1600 px, corrige rotación, < 4.5 MB) y crea el archivo temporal con FileProvider. |
| | `CalculadoraFinanciera`, `Fechas` | Fórmulas financieras y cálculos de fechas (próximo corte/pago, días restantes). |
| services | `RecordatoriosWorker` | Tarea de WorkManager: pide los datos a la API y decide qué avisos tocan. |
| notifications | `NotificationHelper`, `RecordatoriosScheduler` | Canal y notificaciones; programa el Worker cada 6 horas (y una revisión inmediata). |
| database | `NotificacionesDb` | SQLite local: recuerda qué avisos ya se mandaron para no repetirlos. |
| receivers | `BootReceiver` | Reprograma los recordatorios cuando el teléfono se reinicia. |

**Avisos que manda la app:** pagos recurrentes con recordatorio (3 días antes, 1 día antes, el mismo día y si ya venció), corte y pago de tarjetas de crédito (3, 1 y 0 días), ingresos que se repiten (el día que toca), y las alertas financieras (poco dinero, presupuesto, gastos hormiga, sobreendeudamiento; una por día).

**Probar las notificaciones en la exposición:** *Mi perfil → Revisar recordatorios ahora*. Repite avisos ya enviados y llegan en unos segundos (con el usuario `demo` salen varios). Android 13 o más pide permiso de notificaciones la primera vez.

**Fotos:** el servidor solo guarda la **ruta** del archivo en MySQL (tabla `comprobantes`); el JPG queda en `uploads/comprobantes/` y solo se puede ver con sesión.

## Versión final: modo demostración, conexión, historial y ajustes
| Paquete | Archivo | Función |
|---|---|---|
| api | `DemoServer` | "Servidor falso" dentro del teléfono: responde igual que la API PHP pero con datos simulados (se guardan en SharedPreferences). |
| | `ApiClient` | Si el modo demostración está activo no sale a internet. Si hay conexión guarda copia de cada consulta; si no hay, muestra la copia. |
| database | `DatosLocalesDb` | **Historial local**: copia de las consultas (SQLite). Sigue ahí al cerrar y abrir la app y sin internet. |
| utils | `EstadoConexion` | Estado: conectado / sin conexión / demostración. Pinta la barra de color de la parte de arriba (tocarla reintenta). |
| | `PreferenciasApp` | Ajustes del usuario (SharedPreferences). |
| fragments | `AjustesFragment` | Interruptores de recordatorios, dirección del servidor, borrar datos guardados, reiniciar la demo. |

- **Modo demostración:** en el login toca **Probar en modo demostración** (también se ofrece solo cuando el servidor no responde). Funciona sin internet: se pueden agregar, editar y borrar ingresos, gastos, pagos recurrentes y tarjetas, y ver reportes, gráficas, calendario y alertas. Las fotos de comprobantes no están disponibles en la demostración.
- **Sin conexión (con servidor real):** la barra se pone naranja y la app muestra lo último que guardó; no se cierra. Para guardar cambios nuevos sí se necesita conexión.
- **Textos:** los textos de las pantallas y del menú están en `res/values/strings.xml`. Los mensajes que arma el código (errores, avisos) están en los archivos Kotlin.

## Limitaciones conocidas
- Sin conexión solo se pueden **consultar** los datos ya guardados; para agregar o cambiar algo se necesita conexión (o el modo demostración).
- El token de sesión se guarda en SharedPreferences privadas de la app (`allowBackup` desactivado); no se cifra con EncryptedSharedPreferences.
- Las notificaciones se revisan cada 6 horas (mínimo que conviene en Android para ahorrar batería); no son en tiempo exacto. Algunos fabricantes (Xiaomi, Huawei…) frenan tareas en segundo plano: hay que permitirlo en los ajustes de batería de la app.
- La pantalla principal está fija en vertical (así no se pierde la foto al girar el teléfono con la cámara abierta).
- El calendario carga los eventos del mes del día que toques; si cambias de mes deslizando sin tocar un día, toca un día para actualizarlo.


## Módulo de gamificación (v3)

Archivos nuevos: `ArbolView`, `ArbolCardUi`, `LogrosActivity`, `MetasFragment`, `GamificacionApi`, `DemoGamificacion`,
`LogroAdapter`, `MetaAdapter`, `ModelosGamificacion`. Cambios mínimos en: `MainActivity` (2 opciones de menú),
`DashboardFragment` y `fragment_dashboard.xml` (tarjeta del árbol), `ApiClient` (modo demo), manifest, menú y strings.
Requiere que el servidor tenga importado `actualizar_v3_gamificacion.sql`.
