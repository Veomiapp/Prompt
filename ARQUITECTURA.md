# 🎬 Teleprompter Inteligente con IA — Arquitectura v2

## 1. Visión del producto

App de teleprompter para iOS que **se adapta a tu voz mientras te grabas con la cámara frontal**. No solo muestra texto: lo escucha, lo entiende y lo sigue.

### Diferenciadores clave
- **Auto-scroll por voz**: avanza al ritmo real de tu habla, no a velocidad fija.
- **Resaltado palabra-a-palabra**: sigue exactamente dónde estás leyendo.
- **Control por comandos de voz**: "más rápido", "para", "vuelve atrás".
- **Reescritura con IA al vuelo**: simplifica, acorta o reformula un párrafo sin salir de la grabación.
- **Grabación nativa**: vídeo + audio guardados en el carrete, listos para compartir.

---

## 2. Producto y negocio

### 2.1 Modelo de monetización

Estrategia **freemium con suscripción** para cubrir el coste variable de la API de Anthropic sin frenar la adopción.

| Tier | Precio | Qué incluye | Límites |
|---|---|---|---|
| **Free** | 0 € | Teleprompter completo, voz-tracking, grabación, comandos | 3 guiones guardados · 5 reescrituras IA/día · marca de agua opcional al exportar |
| **Pro mensual** | 4,99 €/mes | Todo sin límites + funciones premium | Guiones ilimitados · 100 reescrituras IA/día · sin marca de agua · exportar transcripción |
| **Pro anual** | 39,99 €/año | Mismo Pro con 33% descuento | Igual que mensual |
| **Lifetime** | 79,99 € (one-shot) | Pago único para siempre | Para early adopters |

**Implementación:** StoreKit 2 (`Product`, `Transaction.updates`) + RevenueCat opcional para gestionar recibos sin servidor propio.

**Control de costes IA:**
- Cache local (SwiftData) de cada par `(texto_original, instrucción) → reescritura` con hash. Si el usuario reescribe lo mismo dos veces, no se vuelve a llamar a la API.
- Modelo `claude-haiku-4-5` por defecto (rápido y barato). `claude-sonnet-4-6` solo si el usuario pide "mejora avanzada" en Pro.
- Contador diario por device-ID que resetea a 00:00 hora local. Para Free, hard-stop con CTA a Pro.
- Telemetría de coste por usuario activo para detectar si el modelo de precios necesita ajuste.

### 2.2 Privacidad y guidelines de Apple

**Riesgo principal:** Apple es estricta con apps que (a) acceden a cámara y micrófono, y (b) envían contenido del usuario a un servicio de IA de terceros. Si esto no se documenta correctamente, **rechazo casi seguro** en review.

**Documentos obligatorios antes de TestFlight:**

1. **Política de Privacidad** publicada en una URL propia (GitHub Pages, Notion público o sitio dedicado). Debe cubrir explícitamente:
   - Que el vídeo y el audio **no salen del dispositivo** salvo por acción del usuario al compartir.
   - Que el reconocimiento de voz se hace **on-device** vía Speech.framework, sin enviar audio a servidores.
   - Que **solo el texto del guion** seleccionado se envía a la API de Anthropic cuando el usuario solicita una reescritura. Citar que Anthropic, bajo sus términos comerciales, no entrena con datos enviados vía API.
   - Que no hay tracking publicitario ni terceros que vendan datos.
   - Derechos GDPR/LOPD del usuario (acceso, borrado, portabilidad).

2. **App Privacy Labels** (App Store Connect):
   - "User Content → Audio Data" → Recopilado: NO (queda en device).
   - "User Content → Other User Content" (texto del guion) → Recopilado: SÍ, vinculado al usuario, propósito "App Functionality" únicamente cuando se usa reescritura IA.
   - Sin tracking.

3. **Strings de permisos en `Info.plist`** redactados con claridad (Apple los lee en review):
   - `NSCameraUsageDescription`: "Usamos la cámara frontal para que puedas verte mientras lees el guion. El vídeo se guarda solo en tu dispositivo."
   - `NSMicrophoneUsageDescription`: "Necesitamos el micrófono para grabar el audio y para que el teleprompter siga tu voz al leer. El reconocimiento se hace en tu iPhone, sin enviar audio a internet."
   - `NSSpeechRecognitionUsageDescription`: "El teleprompter usa reconocimiento de voz local para detectar dónde estás leyendo y avanzar el texto automáticamente."
   - `NSPhotoLibraryAddUsageDescription`: "Para guardar tus vídeos grabados en el carrete."

4. **Pantalla de consentimiento explícito** la primera vez que el usuario pulse "Reescribir con IA": modal explicando que ese fragmento de texto se enviará a Anthropic, con opción de aceptar o rechazar. Persistir la elección.

5. **App Tracking Transparency:** no aplica inicialmente porque no se hace tracking, pero documentarlo en la política.

---

## 3. Arquitectura técnica (iOS nativo)

```
┌─────────────────────────────────────────────────┐
│              CAPA DE PRESENTACIÓN                │
│  SwiftUI Views + Cámara overlay (AVFoundation)   │
└─────────────────────┬───────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────┐
│              CAPA DE LÓGICA                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐     │
│  │ Speech   │ │ Script   │ │ AI Service   │     │
│  │ Engine   │ │ Tracker  │ │ (Anthropic)  │     │
│  └──────────┘ └──────────┘ └──────────────┘     │
└─────────────────────┬───────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────┐
│              CAPA DE SERVICIOS                   │
│  Speech.framework | AVFoundation | URLSession    │
│  PhotosLibrary    | SwiftData    | StoreKit 2    │
└──────────────────────────────────────────────────┘
```

### 3.1 Frameworks de Apple

| Framework | Para qué |
|---|---|
| `SwiftUI` (iOS 17+) | Interfaz declarativa moderna |
| `@Observable` macro | Reactividad entre lógica y UI (sustituye a `ObservableObject`/Combine) |
| `AVFoundation` | Captura cámara/audio, gestión rutas (Bluetooth, externos), grabación |
| `Speech` | Reconocimiento on-device (Speech-to-Text) |
| `SwiftData` | Persistencia de guiones, cache de reescrituras IA |
| `PhotosLibrary` | Guardar vídeo final en el carrete |
| `StoreKit 2` | Suscripciones in-app |

### 3.2 Decisión: `@Observable` en lugar de Combine

Para iOS 17+, la macro `@Observable` reduce drásticamente el boilerplate frente a `ObservableObject + @Published`. El `ScriptTracker` queda así:

```swift
@Observable
final class ScriptTracker {
    var currentWordIndex: Int = 0
    var words: [Word] = []
    var confidence: Double = 0

    func processSpeech(_ transcript: String) { /* ... */ }
}
```

La vista lo consume con `@Bindable` o directamente, sin `@StateObject` ni Combine. Resultado: menos código, re-renders más granulares (SwiftUI solo redibuja lo afectado), mejor performance con actualizaciones a 30-60 fps de palabras resaltadas.

**Combine se reserva** únicamente para integraciones con APIs antiguas que devuelven `Publisher` (no es nuestro caso).

### 3.3 Servicio externo
- **Anthropic API (Claude Haiku/Sonnet)** para reescritura inteligente bajo demanda, vía proxy propio.

---

## 4. Componentes principales

### 4.1 `CameraRecorderService`

Gestiona `AVCaptureSession` con cámara frontal + entrada de audio configurable. Graba vídeo con `AVCaptureMovieFileOutput`. La preview va por debajo del texto.

#### Gestión de audio externo (AirPods, Bluetooth, micros con cable)

Cuando el usuario se graba a distancia (típico con el móvil sobre trípode a 1-2 metros), el micro interno capta ruido ambiental que degrada la precisión del Speech.framework. Hay que dar soporte explícito a rutas de audio externas.

**Implementación:**

```swift
import AVFoundation

func configureAudioSession() throws {
    let session = AVAudioSession.sharedInstance()
    try session.setCategory(
        .playAndRecord,
        mode: .videoRecording,
        options: [.allowBluetooth, .allowBluetoothA2DP, .defaultToSpeaker]
    )
    try session.setActive(true)
}

func availableInputs() -> [AVAudioSessionPortDescription] {
    AVAudioSession.sharedInstance().availableInputs ?? []
}

// Reaccionar a cambios de ruta (p. ej. AirPods conectados a media grabación)
NotificationCenter.default.addObserver(
    forName: AVAudioSession.routeChangeNotification,
    object: nil,
    queue: .main
) { notification in
    // Pausar grabación, notificar al usuario, ofrecer reanudar con nueva ruta
}
```

**UX asociada:**
- En la pantalla de setup, selector visible: "Audio: Micro interno / AirPods Pro / [otro]" con icono.
- Detección automática al conectar AirPods, con toast: "AirPods detectados. ¿Usar para audio?".
- Aviso si la ruta cambia durante grabación (Apple detiene la sesión y hay que reanudar).

### 4.2 `SpeechRecognitionService`

Usa `SFSpeechRecognizer` con `requiresOnDeviceRecognition = true`. Stream de palabras con timestamps.

#### Configuración de idioma

**Decisión de producto:** ofrecer las opciones, pero por defecto **español** (mercado inicial), con detección automática solo cuando el usuario lo active explícitamente.

```swift
@Observable
final class SpeechSettings {
    enum LanguageMode: String, Codable {
        case auto       // Detecta del primer fragmento reconocido
        case spanish    // es-ES
        case latam      // es-MX, es-AR según locale
        case english    // en-US
        case custom     // Usuario eligió uno específico
    }

    var mode: LanguageMode = .spanish
    var customLocale: Locale? = nil
}
```

**UX:**
- Por defecto, el idioma se hereda del sistema (`Locale.current`) si está soportado por Speech.framework.
- En los ajustes del guion concreto: dropdown "Idioma del guion" con override por proyecto (alguien puede tener iPhone en español pero grabar un vídeo en inglés).
- Al crear un guion, sugerir idioma analizando el texto con `NLLanguageRecognizer` de Apple (gratis, on-device).

**Limitación documentada:** Speech.framework on-device tiene calidad variable según idioma. Inglés y español funcionan muy bien; lenguas minoritarias pueden necesitar fallback al modo cloud (con consentimiento del usuario).

### 4.3 `ScriptTracker` ← **el corazón del producto**

Algoritmo de alineamiento aproximado (Smith-Waterman sobre ventana deslizante) para comparar palabras reconocidas contra el guion. Tolera errores del reconocedor, muletillas y saltos.

Estado expuesto vía `@Observable`:
- `currentWordIndex`: posición actual en el guion.
- `confidence`: 0-1, certeza del tracking (para feedback visual).
- `recentDrift`: cuánto se ha desviado el usuario del guion (útil para detectar improvisación).

### 4.4 `VoiceCommandRouter`

Detecta frases reservadas ("pausa", "más rápido", "más lento", "reinicia", "reescribe") sin interferir con el tracking. Las palabras-comando se identifican por contexto (silencio antes y después + match exacto).

### 4.5 `AIRewriteService`

Llama a la API de Anthropic con el párrafo seleccionado:
- Modelo por defecto: `claude-haiku-4-5` (rápido, barato).
- Cache local con hash SHA256 de `(texto + instrucción)`.
- Timeout 8s, reintento una vez, fallback a "no se pudo reescribir, prueba más tarde".

**Importante de seguridad:** la API key de Anthropic NUNCA va embebida en la app. Se monta un microservicio proxy (Cloudflare Workers o Vercel Functions) que:
- Recibe la petición autenticada con el receipt de StoreKit del usuario.
- Verifica que el usuario es Pro o tiene cuota Free disponible.
- Llama a Anthropic con la key del servidor.
- Devuelve la respuesta al cliente.

Coste estimado: ~5€/mes en infraestructura para los primeros miles de usuarios.

---

## 5. UX / UI — Experiencia de lectura

La diferencia entre un teleprompter usable y uno frustrante está en **micro-detalles de legibilidad**. Estos son los puntos no negociables del MVP:

### 5.1 Personalización de lectura

Panel accesible con un swipe desde la pantalla de grabación, sin salir del modo cámara:

| Ajuste | Rango | Por qué |
|---|---|---|
| **Tamaño de fuente** | 18-56 pt | Distancia variable al móvil (mano vs trípode a 2m) |
| **Opacidad del fondo del texto** | 0-90% | Cuando el fondo del vídeo es claro o movido, el texto se pierde sin un velo oscuro detrás |
| **Anchura del texto** | 60-100% del ancho | **Márgenes estrechos = menos movimiento horizontal de ojos** = menos "ojos de robot leyendo" en cámara |
| **Velocidad base** (modo no-voz) | 50-300 ppm | Para usuarios que prefieren no usar tracking por voz |
| **Espaciado entre líneas** | 1.2-2.0 | Algunos prefieren más aire para no perderse |
| **Color del texto** | Blanco / Crema / Amarillo suave | Crema y amarillo cansan menos que blanco puro en sesiones largas |
| **Modo espejo** | On/Off | Para uso con réflex físico de teleprompter (cristal a 45°) |

**Persistencia:** preferencias guardadas globalmente en `@AppStorage`, con override opcional por guion.

### 5.2 Punto de enfoque visual permanente

**Problema:** si el usuario mira al texto en el centro de la pantalla, en cámara se ve mirando "abajo", no a la lente. Hay que forzar visualmente que la mirada quede lo más cerca posible de la lente frontal del iPhone.

**Solución de UI:**

1. **Texto activo anclado arriba.** La palabra "actual" no está en el centro vertical de la pantalla, sino en el **tercio superior**, justo bajo la zona de la lente frontal.

2. **Indicador visual permanente** apuntando a la zona de lectura activa:
   - Una **línea horizontal fina dorada** a 1/3 del top, de borde a borde.
   - Dos **flechas tipo "‹ ›"** sutiles a izquierda y derecha de la línea, para anclar la mirada periférica.
   - Sobre la línea, un **micro-punto** indicando la posición exacta de la lente (calculable por modelo de iPhone vía `UIDevice` y tabla interna).

3. **Gradiente de atención.** Las palabras a más de 5 líneas de la actual se difuminan con `opacity: 0.3` y blur sutil, para que el ojo no se distraiga leyendo lo que viene en 30 segundos.

4. **Ventana de lectura.** Solo se muestran ~7 líneas a la vez. El resto está "consumido" o "futuro" y queda fuera del área de focus.

```
┌─────────────────────────────┐
│  ●  ←───── ZONA LENTE ─────│ ← cámara real del iPhone
│                              │
│     ──────────────────       │ ← línea dorada (focus line)
│  ‹  Palabra actual aquí  ›  │ ← TEXTO ACTIVO
│     siguiente línea          │
│     siguiente línea          │
│     más texto futuro         │
│     ░░ difuminado ░░         │
│                              │
│        [vídeo en vivo]       │
│                              │
│   [↺]    [● REC]    [⚙]     │ ← controles abajo
└─────────────────────────────┘
```

### 5.3 Detalles adicionales

- **Modo "manos libres":** una vez iniciada la grabación, la pantalla no acepta toques accidentales en los primeros 2 segundos.
- **Vibración háptica sutil** al alcanzar el final del guion (`UIImpactFeedbackGenerator`).
- **Cuenta atrás 3-2-1** opcional antes de empezar, para que el usuario respire.
- **Botón de "rescate"** flotante: si el tracking por voz se desincroniza, un tap grande pausa el avance y vuelve al modo manual sin perder la grabación.

---

## 6. Roadmap por fases

### **Fase 0 — Validación (HOY)** ✅
Prototipo web HTML/JS funcional. Cámara, voz tracking, grabación, comandos.

### **Fase 1 — App nativa básica (semana 1-2)**
- Proyecto Xcode con SwiftUI (iOS 17+, `@Observable`)
- Captura cámara + grabación con gestión de rutas de audio (Bluetooth/AirPods)
- Reconocimiento voz on-device con selector de idioma
- Lista de guiones (CRUD con SwiftData)
- Permisos correctos en `Info.plist`

### **Fase 2 — Inteligencia (semana 3-4)**
- ScriptTracker con alineamiento de palabras
- Resaltado en tiempo real
- Comandos por voz
- Panel de personalización de lectura (fuente, opacidad, anchura, espejo)
- Focus line permanente y zona de lente

### **Fase 3 — IA generativa + monetización (semana 5-6)**
- Microservicio proxy para API Anthropic (Cloudflare Workers)
- UI de reescritura con consentimiento explícito
- Cache local de reescrituras
- Integración StoreKit 2 (Free / Pro mensual / anual / Lifetime)
- Paywall y gestión de cuotas

### **Fase 4 — Producción (semana 7-8)**
- **Crash reporting:** TelemetryDeck (privacidad-first, agregado, sin IDs personales) o Firebase Crashlytics como alternativa.
- **Analytics de uso anónimas:** TelemetryDeck para eventos clave (grabaciones completadas, reescrituras usadas, churn por pantalla).
- Política de privacidad publicada
- App Privacy Labels rellenados en App Store Connect
- TestFlight con beta testers reales
- Pulido de animaciones, vibración háptica, onboarding
- Submit a la App Store

---

## 7. Decisiones técnicas clave

**¿Por qué Speech.framework on-device y no Whisper?**
Latencia 50ms vs 1-2s. Gratis, privado, sin servidor. Para teleprompter la latencia baja es innegociable.

**¿Por qué `@Observable` y no Combine?**
iOS 17+ permite reactividad declarativa con menos código y mejor performance. Combine queda solo para puentes con APIs antiguas.

**¿Por qué Anthropic y no OpenAI?**
Claude maneja mejor matices de tono conversacional para reescritura. Haiku 4.5 es rápido y barato para reescrituras cortas.

**¿Por qué proxy y no API key embebida?**
Una key embebida en el binario es trivialmente extraíble. El proxy permite además gestionar cuotas, validar suscripciones y cambiar de proveedor sin actualizar la app.

**¿Por qué TelemetryDeck sobre Firebase?**
TelemetryDeck es europeo, GDPR-friendly por diseño, no usa identificadores únicos, y pasa los App Privacy Labels sin marcar "tracking". Firebase es más completo pero obliga a declarar tracking aunque no lo uses para publicidad.

---

## 8. Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Reconocedor falla con ruido | Soporte AirPods/micros externos + modo manual de respaldo |
| Speech.framework limita ~1 min continuo | Reiniciar sesión cada 50s sin perder estado |
| Costes API descontrolados | Cache local + hard-stop en Free + telemetría de coste/usuario |
| Permisos denegados | Onboarding claro + strings de `Info.plist` honestos |
| Rechazo de Apple por privacidad | Política publicada + consentimiento explícito al usar IA + Privacy Labels correctos |
| Cambio de ruta audio durante grabación | Listener de `routeChangeNotification` + UX de reanudación |
| API key extraída del binario | Proxy server, jamás embeber la key |
| Crashes en producción sin visibilidad | TelemetryDeck desde Fase 4, antes de TestFlight |

---

## 9. Próximos pasos

1. **Probar el prototipo web** con un guion real (subir a Netlify Drop).
2. Validar la experiencia: ¿el tracking por voz funciona contigo? ¿la legibilidad sobre el vídeo es aceptable?
3. Si convence, **Fase 1**: te genero el proyecto Xcode inicial con SwiftUI + `@Observable` + cámara + permisos correctos, paso a paso.
