# Cybersecurity Associate Exam

Updated on October 22, 2026

**Guía de estudio · Cybersecurity Associate Exam**

> Certificación: Cybersecurity Certification · Nivel: Associate · Versión de la guía: octubre de 2026

## **1. Ficha del examen**

|   |   |
|---|---|
|**Elemento**|**Dato**|
|Nivel|Associate|
|Formato de pregunta|Escenario con 4 opciones y una sola respuesta correcta|
|Duración|60 minutos|
|Puntaje de aprobación configurado|60|
|Intentos máximos|2|
|Banco de preguntas|60 preguntas de examen y 20 de simulador|
|Dificultad del banco|Mitad básica y mitad intermedia|

**Lo que no se informa:** la ficha no indica cuántas preguntas se presentan en cada intento ni si el puntaje de aprobación se expresa como porcentaje o como puntos. No hagas suposiciones sobre esos dos datos; consulta las condiciones que muestre la plataforma al iniciar el examen.

## **2. Cómo usar esta guía**

- **Estudia en orden:** primero fundamentos, tríada CIA y riesgo (4.1 a 4.3); luego ataques (4.4 a 4.7); al final controles y gestión (4.8 a 4.17).
    
- **Lee cada escenario buscando cuatro piezas:** activo, amenaza, impacto (C, I o D) y restricción (presupuesto, rapidez, facilidad de uso, continuidad). La respuesta correcta reduce ese riesgo respetando esa restricción.
    
- **Usa el simulador como diagnóstico:** anota qué sección fallaste y vuelve a ella en la sección 4.
    
- **Resuelve la sección 7 sin mirar las respuestas** y luego lee la sección 8 completa: entender por qué fallan los distractores enseña tanto como la clave.
    

## **3. Temario y peso**

|   |   |   |
|---|---|---|
|**Sección de la guía**|**Qué evalúa**|**Peso aproximado en el banco (%)**|
|1. Fundamentos de ciberseguridad|Alcance y marcos de protección|5,0|
|2. Principios CIA|Principio afectado y su control|7,5|
|3. Amenazas, vulnerabilidades, ataques y riesgo|Conceptos y priorización|7,5|
|4. Tipos de ciberamenazas|Delito, espionaje, ciberterrorismo, amenaza interna|6,2|
|5. Malware|Familias y respuesta|11,2|
|6. Ingeniería social y phishing|Manipulación y sus controles|8,8|
|7. Ataques de red y aplicaciones|DDoS, hombre en el medio, inyección SQL, desbordamiento, clickjacking|11,2|
|8. Identidad y control de acceso|Autenticación, autorización, MFA, contraseñas|10,0|
|9. Privacidad, dark web y anonimato|Dark web, deep web, límites de Tor|2,5|
|10. Cifrado y comunicaciones|Función del cifrado, AES, seguridad Wi-Fi|5,0|
|11. Hacking y ética|Autorización, sombreros, hacktivistas y actores estatales|3,8|
|12. Consecuencias y resiliencia|Impacto completo, continuidad y recuperación|3,8|
|13. Buenas prácticas|Parches, usuario final, copias de seguridad, RPO y RTO|6,2|
|14. Red, aplicaciones, nube, bases de datos e IoT|Segmentación, secretos, responsabilidad compartida, IoT|6,2|
|15. Respuesta ante incidentes|Preparación, detección, contención, erradicación, recuperación, lecciones|3,8|
|16. Ruta de estudio|Relacionar cada ataque con sus controles|1,2|
|17. Síntesis|Defensa por capas (transversal)|0|

Porcentajes redondeados a un decimal.

## **4. Contenidos por sección**

### **4.1 Fundamentos de ciberseguridad**

**Lo que debes dominar:** el alcance de la protección, el papel del inventario de activos y la diferencia entre los tres marcos de seguridad.

**Conceptos clave:**

- **Ciberseguridad:** tecnologías, procesos y políticas que protegen sistemas, redes, dispositivos, aplicaciones, identidades y datos frente a amenazas digitales. Busca reducir la probabilidad de incidentes, limitar su impacto y sostener la operación.
    
- **Alcance:** no es solo antivirus. Abarca servidores, redes, móviles, nube, bases de datos, aplicaciones web, sistemas industriales, IoT y cuentas en redes sociales.
    
- **Activo y riesgo:** un activo es todo lo que tiene valor (datos, sistemas, servicios, reputación). El riesgo combina la probabilidad de que una amenaza aproveche una vulnerabilidad con el impacto resultante. Sin inventario de activos no se sabe qué proteger; los controles se eligen según el riesgo.
    
- **Seguridad informática:** foco en los sistemas computacionales y su entorno tecnológico.
    
- **Seguridad de la información:** foco en la información en cualquier formato: digital, impreso o verbal (una conversación telefónica, un expediente en un archivador).
    
- **Ciberseguridad:** protege información y servicios en el ciberespacio, frente a amenazas que usan redes, software, identidades y dispositivos conectados.
    
- **Marco de referencia:** el NIST CSF 2.0 organiza la gestión del riesgo en seis funciones: Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar; un programa equilibrado no se queda en la prevención.
    

**Cómo decidir en un escenario:**

- Si alguien cree que una sola herramienta basta, prioriza el inventario de activos y controles según el riesgo.
    
- Si hay datos en papel o conversaciones, el marco es la seguridad de la información.
    
- Si se inicia un programa con poco presupuesto, combina identificación, prevención básica y preparación para responder y recuperar.
    

**Errores frecuentes:** confundir herramienta con objetivo; dejar fuera nube, móviles o redes sociales.

### **4.2 Principios de seguridad: confidencialidad, integridad y disponibilidad**

**Lo que debes dominar:** identificar qué principio se vio afectado en un incidente y qué control lo protege.

**Conceptos clave:**

- **Confidencialidad:** solo quien está autorizado accede a la información. Una carpeta sensible abierta a todo el personal es un fallo de confidencialidad aunque nadie la modifique. Controles: autenticación, autorización por roles, cifrado, clasificación, mínimo privilegio. También cuenta el canal: es mejor enviar un aviso sin datos y que la persona consulte en un portal autenticado.
    
- **Integridad:** los datos se mantienen exactos y completos; todo cambio es autorizado y rastreable. Controles: control formal de cambios, registros de auditoría (quién, cuándo, valor anterior y nuevo), firmas digitales y hash, validación de entradas, separación de funciones.
    
- **Disponibilidad:** el servicio está accesible cuando se necesita. Controles: redundancia y balanceo de carga (eliminar puntos únicos de falla), réplica en otro sitio, monitoreo de capacidad, planes de continuidad y recuperación probados, protección contra DDoS.
    

**Cómo decidir en un escenario:**

- "Lo vieron personas que no debían": confidencialidad, y el control es restringir accesos o cifrar.
    
- "Cambió sin autorización y no sabemos quién fue": integridad, y el control combina registros de auditoría con control de cambios. Fíjate en si el escenario pide **detectar y atribuir** (auditoría) o **impedir** (control de acceso y aprobación).
    
- "Se cayó y se perdieron ventas": disponibilidad y redundancia; si debe resistir la caída de un centro de datos, réplica en otro sitio con plan ensayado.
    

**Errores frecuentes:** proponer cifrado para un problema de integridad o disponibilidad; responder a un punto único de falla solo con copias (recuperan, pero no evitan la caída).

### **4.3 Amenazas, vulnerabilidades, ataques y riesgo**

**Lo que debes dominar:** separar amenaza, vulnerabilidad y ataque, y priorizar por exposición.

**Conceptos clave:**

- **Amenaza:** fuente potencial de daño, intencional (criminales, hacktivistas, estados, empleados) o no (errores de configuración, fallos, desastres). No implica que el daño ya ocurrió.
    
- **Vulnerabilidad:** debilidad aprovechable (software sin parche, configuración insegura, red plana, falta de un control). **Explotación:** su uso efectivo para un resultado no autorizado.
    
- **Ciberataque:** acción intencional para robar, exponer, alterar, deshabilitar o destruir activos. **Ciberdelito:** su dimensión ilegal (fraude, extorsión, robo de identidad, venta de datos).
    
- **Priorización:** primero lo expuesto a internet, conocido y con explotación activa (CISA publica el catálogo KEV de vulnerabilidades explotadas). Si no hay parche, se reduce la exposición (VPN, lista de direcciones permitidas, mitigación del fabricante) y se intensifica el monitoreo.
    

**Cómo decidir en un escenario:**

- En un registro de riesgos, el actor capaz de dañar es la amenaza; el servidor sin parche o la falta de MFA son vulnerabilidades.
    
- Si un error humano dejó un servicio expuesto, sigue siendo un tema de seguridad: la amenaza no requiere intención y el control es el control de cambios.
    
- Ante una extorsión por datos supuestamente robados, sin afectación visible: activa el plan de respuesta, preserva evidencia, valida si la fuga es real y comunica a autoridades y asesoría legal. No pagar a ciegas ni ignorar.
    
- Robo de información sin interrupción ni cifrado: ataque que afecta la confidencialidad, con fines de espionaje si el beneficiario es un competidor o un estado.
    

**Errores frecuentes:** llamar amenaza a una vulnerabilidad; priorizar ignorando la exposición.

### **4.4 Tipos principales de ciberamenazas**

**Lo que debes dominar:** clasificar amenazas por motivación, origen y objetivo, y elegir defensas acordes.

**Conceptos clave:**

- **Delito cibernético:** motivación económica y cadena especializada: unos desarrollan malware, otros venden **accesos iniciales** (por ejemplo, escritorio remoto expuesto), otros despliegan ransomware.
    
- **Ataques con fines estratégicos:** espionaje, sabotaje o influencia geopolítica. Los actores patrocinados por estados tienen recursos y paciencia; persisten durante meses y atacan también a proveedores de su objetivo real (cadena de suministro). Como el antivirus y el firewall no bastan frente a un adversario persistente, se suman fuentes de inteligencia sobre sus técnicas, vigilancia permanente de la actividad y un control estricto de las cuentas con privilegios elevados.
    
- **Ciberterrorismo:** busca miedo o interrupción de servicios esenciales (agua, energía, salud); exige proteger y segmentar los sistemas de control industrial.
    
- **Amenazas internas:** usuarios con acceso legítimo o cuentas secuestradas, con o sin intención. Controles: mínimo privilegio, separación de funciones (quien crea un proveedor no aprueba sus pagos), monitoreo de comportamiento y revocación de accesos integrada al proceso de retiro con recursos humanos.
    

**Cómo decidir en un escenario:**

- Acceso remoto expuesto a internet: quitar la exposición directa, usar VPN con MFA y revisar cuentas.
    
- Si el riesgo es fraude interno sin detener la operación: separación de funciones más monitoreo.
    
- Si el problema son cuentas de exempleados activas: la solución sostenible es un proceso, no una limpieza puntual.
    
- Sistemas de control de un servicio esencial en la red administrativa: segmentarlos y protegerlos primero.
    

**Errores frecuentes:** responder a un actor persistente con "más antivirus"; limpiar cuentas sin cambiar el proceso que las dejó activas.

### **4.5 Malware y familias principales**

**Lo que debes dominar:** reconocer cada familia por su comportamiento y responder correctamente.

**Conceptos clave:**

- **Malware:** software para dañar, controlar, espiar, extorsionar o abusar de sistemas. No siempre destruye: un proceso desconocido que persiste al reiniciar y envía datos al exterior se trata como malware aunque no haya daño visible.
    
- **Virus:** se adhiere a archivos o programas y se propaga cuando se ejecutan o comparten (por ejemplo, en memorias USB). Control: escaneo y restricción de medios extraíbles.
    
- **Gusano:** se replica de forma autónoma por la red aprovechando vulnerabilidades, sin que el usuario abra nada. Lo frena corregir la vulnerabilidad que usa para entrar y dividir la red en zonas que limiten su alcance.
    
- **Troyano:** aparenta ser software útil para que el usuario lo ejecute y oculta una función maliciosa. Control: software solo de fuentes autorizadas y privilegios mínimos.
    
- **Ransomware:** cifra o bloquea y exige pago; a menudo también roba datos y amenaza con publicarlos. Defensas: copias desconectadas o inmutables y separadas del servidor (una unidad siempre montada se cifra con todo lo demás), segmentación, parches, bloqueo de macros externas, filtrado de correo, MFA y plan de respuesta.
    
- **Spyware, keylogger y adware:** el spyware recopila actividad sin consentimiento; el keylogger registra pulsaciones; el adware inyecta publicidad y redirecciones, a menudo como extensión del navegador. Ante un keylogger, aísla el equipo y cambia las contraseñas **desde otro dispositivo confiable**; ante extensiones abusivas, aplica una lista de extensiones aprobadas.
    
- **Botnet:** red de equipos comprometidos para DDoS, spam, fraude o minería. Señales: CPU alta sin uso, conexiones a direcciones desconocidas, avisos del proveedor de internet. Se desconecta el equipo de la red, se conservan los registros, se elimina el origen del compromiso y, si el sistema ya no recibe actualizaciones, se sustituye.
    

**Cómo decidir en un escenario:**

- Propagación sin interacción del usuario: gusano. Propagación al ejecutar archivos compartidos: virus. Programa "útil" instalado por el usuario con función oculta: troyano.
    
- Si el escenario pide limitar tres medidas con un vector dominante (correo, macros, red plana), elige las que atacan directamente esos vectores.
    
- Si la pregunta es sobre proteger las copias frente a ransomware, la respuesta gira en torno a desconexión, inmutabilidad y separación.
    

**Errores frecuentes:** formatear sin preservar evidencia; restaurar sin erradicar.

### **4.6 Ingeniería social, phishing y manipulación humana**

**Lo que debes dominar:** reconocer las palancas psicológicas y aplicar controles de verificación, técnicos y de capacitación.

**Conceptos clave:**

- **Ingeniería social:** manipula con confianza, urgencia, autoridad o miedo, suplantando a soporte, bancos, proveedores o directivos. Defensa: capacitación y **verificación por un canal alterno ya registrado** (el número conocido, nunca el del mensaje). Ningún soporte legítimo pide tu contraseña.
    
- **Fraude del correo corporativo (BEC):** falso directivo que pide cambiar una cuenta bancaria o pagar con urgencia. Control: verificación y doble aprobación de cambios bancarios.
    
- **Phishing:** engaño por correo, SMS, llamada o sitio falso. El **spear phishing** usa datos reales de la víctima y es más peligroso. Señales: dominios parecidos, enlaces acortados, urgencia, adjuntos inesperados (los comprimidos con contraseña evaden la inspección del filtro).
    
- **Ante un mensaje sospechoso:** no abrir enlaces ni adjuntos, reportar por el canal definido y verificar entrando por el sitio o la aplicación oficial.
    
- **Pharming:** el usuario escribe bien la dirección y llega a un sitio falso, por manipulación de DNS o de configuraciones. Si ocurre en una sola oficina, revisa su DNS.
    
- **Gestor de contraseñas:** solo autocompleta en el dominio exacto registrado, lo que alerta al usuario ante un dominio parecido. FIDO2 y passkeys protegen aún más porque están ligados al dominio legítimo.
    

**Cómo decidir en un escenario:**

- Si la pregunta es "qué debe hacer el empleado", la respuesta es conductual: no interactuar, verificar por canal oficial, reportar.
    
- Si pregunta qué debe implementar la empresa, la respuesta es técnica o de proceso: filtrado, MFA resistente a phishing, gestor de contraseñas, verificación de cambios bancarios, capacitación dirigida.
    

**Errores frecuentes:** responder al remitente para confirmar; tomar el candado HTTPS como prueba de legitimidad; sancionar al usuario como única medida.

### **4.7 Ataques de red y aplicaciones**

**Lo que debes dominar:** asociar cada ataque con su principio afectado y con su defensa principal.

**Conceptos clave:**

- **DoS y DDoS:** impiden que el servicio responda; en DDoS el tráfico viene de muchos orígenes, a menudo una botnet. Si se satura el enlace, se necesita un servicio de mitigación DDoS o una CDN que absorba el tráfico antes de llegar, más escalamiento y un procedimiento con el proveedor.
    
- **Hombre en el medio:** el atacante se interpone para leer o modificar la comunicación, típicamente en Wi-Fi públicas. Controles: TLS con validación estricta de certificados (aceptar cualquier certificado anula TLS), VPN en redes no confiables y HSTS.
    
- **Inyección SQL:** la entrada del usuario se mezcla con el texto de la consulta. Defensa principal según OWASP: **consultas parametrizadas**. Si otra falla escapara, el daño lo acotan una cuenta de servicio con pocos permisos y errores que no revelen tablas ni columnas; se añade validación con lista blanca.
    
- **Desbordamiento de búfer:** se escriben más datos de los que caben en memoria (típico de C y C++); puede bloquear el servicio o permitir ejecución de código. Defensas: validar longitudes, funciones de copia acotadas, lenguajes con gestión de memoria, protecciones del compilador y del sistema (canarios, `_FORTIFY_SOURCE`, ASLR, memoria no ejecutable) y fuzzing.
    
- **Clickjacking:** un sitio externo carga tu página en un marco invisible para provocar clics. Defensa: cabecera HTTP `Content-Security-Policy: frame-ancestors 'none'` (o `'self'`), con `X-Frame-Options: DENY` como respaldo.
    

Ejemplo defensivo de consulta parametrizada (Python con `sqlite3`); la entrada viaja siempre como dato, incluso si contiene comillas:

```
import sqlite3

con = sqlite3.connect(":memory:")
con.execute("CREATE TABLE clientes (id INTEGER PRIMARY KEY, apellido TEXT)")
con.executemany("INSERT INTO clientes (apellido) VALUES (?)",
                [("O'Brien",), ("Gómez",), ("Ruiz",)])

def buscar(apellido):
    # La entrada viaja como parámetro: el motor la trata siempre como dato.
    cur = con.execute("SELECT id, apellido FROM clientes WHERE apellido = ?",
                      (apellido,))
    return cur.fetchall()

print(buscar("O'Brien"))   # [(1, "O'Brien")]
print(buscar("Pérez"))     # []
```

Ejemplo defensivo de copia con límite en C (rechaza la entrada si no cabe, en lugar de desbordar o truncar en silencio):

```
#include <stdio.h>
#include <string.h>

#define MAX_NOMBRE 16

/* Devuelve 0 si copió, -1 si la entrada no cabe. */
int copiar_nombre(char *destino, size_t tam, const char *origen) {
    size_t largo = strnlen(origen, tam);
    if (largo >= tam) {
        return -1;
    }
    memcpy(destino, origen, largo + 1);
    return 0;
}

int main(void) {
    char nombre[MAX_NOMBRE];
    printf("%d\n", copiar_nombre(nombre, sizeof nombre, "ana"));                       /* 0  */
    printf("%d\n", copiar_nombre(nombre, sizeof nombre, "un_nombre_demasiado_largo")); /* -1 */
    return 0;
}
```

**Cómo decidir en un escenario:**

- Saturación del enlace desde miles de orígenes: mitigación externa (servicio DDoS o CDN), no ampliar el servidor.
    
- Personal en Wi-Fi de hoteles: VPN corporativa. Aplicación que acepta cualquier certificado: validación estricta.
    
- Concatenación de texto en SQL: parametrizar. Si ya está parametrizado y se pide "limitar el daño", privilegios mínimos y errores genéricos.
    
- Copia sin comprobar longitud: validar límites y usar funciones acotadas; antes de un lanzamiento, sumar fuzzing y protecciones del compilador.
    

**Errores frecuentes:** usar el escape de caracteres como defensa principal (OWASP lo desaconseja); creer que bloquear algunas IP detiene un DDoS.

### **4.8 Identidad, autenticación y control de acceso**

**Lo que debes dominar:** autenticación frente a autorización, mínimo privilegio, tipos de MFA y política de contraseñas vigente.

**Conceptos clave:**

- **Autenticación:** verifica quién eres. **Autorización:** decide qué puedes hacer una vez autenticado. Un sistema con contraseña y MFA, pero donde todos ven todo, falla en autorización, no en autenticación.
    
- **Mínimo privilegio:** cada identidad recibe solo lo que su tarea exige (por ejemplo, solo lectura). Los permisos temporales vencen y quedan registrados; las revisiones periódicas eliminan permisos acumulados.
    
- **Factores de autenticación:** algo que sabes (contraseña, PIN), algo que tienes (teléfono, llave de seguridad), algo que eres (huella, rostro). MFA exige factores de **categorías distintas**; contraseña más PIN no es MFA.
    
- **MFA:** evita que una contraseña robada baste. No todos los métodos resisten igual:
    
    - SMS, códigos de un solo uso y push simple **no** resisten phishing.
        
    - **Fatiga de MFA:** el atacante envía solicitudes hasta que el usuario aprueba una. Mitigación: **coincidencia de números** y límite de notificaciones; NIST SP 800-63B-4 ya no acepta el modelo de solo aprobar.
        
    - **FIDO2/WebAuthn** (llaves de seguridad, passkeys) es el método resistente a phishing de amplia disponibilidad; priorízalo en cuentas críticas.
        
    - **Recuperación:** nada de preguntas personales; verificar identidad por canal confiable, registrar y emitir un factor nuevo.
        
- **Contraseñas (NIST SP 800-63B-4, julio de 2025):** mínimo 15 caracteres si son el único factor y 8 si forman parte de MFA; sin reglas de composición; **sin cambios periódicos forzados** (solo ante compromiso); verificación contra listas de filtradas; permitir gestores y pegar; limitar intentos. La reutilización es el gran riesgo y se resuelve con un gestor corporativo.
    
- **Almacenamiento:** nunca en texto plano ni cifrado reversible; hash lento con sal (OWASP recomienda Argon2id).
    

**Cómo decidir en un escenario:**

- "Contraseña robada permitió entrar": habilitar MFA.
    
- "Aprobó una notificación para que dejaran de llegar": coincidencia de números ahora y FIDO2 para cuentas críticas.
    
- "Ve más de lo que necesita": autorización por rol y mínimo privilegio.
    
- "Usuarios crean variaciones predecibles por cambios frecuentes": contraseñas largas, verificación contra listas de filtradas y MFA, eliminando la rotación forzada.
    

**Errores frecuentes:** creer que todo MFA es igual; mantener la rotación periódica forzada como buena práctica.

### **4.9 Privacidad, dark web y anonimato**

**Lo que debes dominar:** deep web frente a dark web, respuesta ante credenciales filtradas y límites de Tor.

**Conceptos clave:**

- **Deep web:** todo contenido no indexado por buscadores: correos, intranets, portales con inicio de sesión, bases de datos protegidas. Es la mayor parte de internet y es legítima.
    
- **Dark web:** parte accesible solo con herramientas especiales (como Tor), usada tanto para privacidad legítima como para mercados ilícitos donde se venden credenciales, datos robados, malware y accesos iniciales.
    
- **Credenciales propias en venta:** restablecerlas, cerrar sesiones, revisar accesos recientes, confirmar MFA e investigar el origen.
    
- **Tor:** oculta el origen del tráfico, pero no protege de la conducta: iniciar sesión con la identidad real o abrir descargas en el equipo conectado rompe el anonimato. Separa identidades y abre archivos en entornos aislados.
    
- **Privacidad** es control legítimo sobre la exposición y el uso de la información; no es lo opuesto de la seguridad.
    

**Cómo decidir en un escenario:** si la pregunta es sobre anonimato, busca la opción que corrige la conducta del usuario, no la que cambia de navegador.

**Errores frecuentes:** decir que la deep web es ilegal; creer que Tor cifra o protege todo el equipo.

### **4.10 Cifrado y protección de comunicaciones**

**Lo que debes dominar:** cifrado en reposo y en tránsito, algoritmos estándar y configuración Wi-Fi.

**Conceptos clave:**

- **Cifrado:** protege la **confidencialidad**. En reposo: disco completo en portátiles, bases de datos, copias. En tránsito: TLS, VPN.
    
- **Principio de Kerckhoffs:** la seguridad depende del secreto de la clave, no del algoritmo. Usa estándares revisados como **AES** (FIPS 197) con buena gestión de claves; desconfía de algoritmos secretos.
    
- **Cifrado frente a hash:** el cifrado es reversible con la clave; el hash es de una vía y verifica integridad (comparar el hash publicado de un instalador).
    
- **Wi-Fi:**
    
    - **WEP:** roto; no debe usarse.
        
    - **WPA (original, con TKIP):** también obsoleto.
        
    - **WPA2 con AES (CCMP):** mínimo aceptable cuando hay dispositivos que no soportan WPA3.
        
    - **WPA3:** estándar actual; obligatorio para dispositivos Wi-Fi CERTIFIED; mejor resistencia a la adivinación de contraseñas (WPA3-Personal) y exige marcos de gestión protegidos.
        
    - Además: firmware actualizado, clave robusta, WPS desactivado y **red de invitados aislada** de equipos internos y de pago.
        

**Cómo decidir en un escenario:** pérdida o robo de equipos: cifrado de disco. Red de invitados que comparte segmento con sistemas internos: segmentar y separar redes, y cifrar la red interna con WPA3 (o WPA2 si hay incompatibilidad). Equipo heredado con WEP que admite actualizarse: actualizar firmware y configurar WPA3 o WPA2.

**Errores frecuentes:** pensar que ocultar el nombre de la red (SSID) o filtrar por MAC protege; poner WPA como opción "moderna"; confiar en algoritmos secretos.

### **4.11 Hacking, perfiles de atacantes y ética**

**Lo que debes dominar:** qué hace legítimo el hacking y cómo la motivación del atacante orienta la defensa.

**Conceptos clave:**

- **Hacker:** originalmente, persona curiosa con la tecnología; hoy se distingue por **intención, autorización y legalidad**.
    
- **Sombrero blanco:** actúa con **autorización formal y alcance documentado** (pruebas de penetración, auditorías). Esa autorización previa es lo que convierte la actividad en hacking ético.
    
- **Sombrero negro:** busca beneficio ilícito o daño. **Sombrero gris:** actúa sin permiso formal, aunque sin intención claramente destructiva; sigue siendo una conducta con riesgo legal.
    
- **Programas de recompensas:** reglas publicadas de alcance, métodos permitidos, canal de reporte y plazos de corrección.
    
- **Hacktivistas:** persiguen causas políticas o sociales; sus técnicas típicas son DDoS contra sitios visibles, desfiguración de páginas y filtración de información. Ante una amenaza hacktivista se refuerzan protección DDoS, seguridad del sitio y monitoreo de filtraciones.
    
- **Actores patrocinados por estados:** objetivos estratégicos, recursos avanzados y persistencia. Un atacante oportunista busca blancos fáciles; uno estratégico insiste y se adapta.
    

**Errores frecuentes:** pensar que un contrato verbal basta; creer que el sombrero gris es legal porque "avisó después".

### **4.12 Consecuencias de incidentes y valor de la resiliencia**

**Lo que debes dominar:** estimar el impacto completo de un incidente y diferenciar continuidad, recuperación y resiliencia.

**Conceptos clave:**

- **Impacto:** va mucho más allá de restaurar equipos: multas, avisos obligatorios, litigios, clientes que se van, reputación dañada y perjuicios a terceros.
    
- **Resiliencia:** capacidad de resistir, responder, recuperarse y aprender.
    
- **Continuidad del negocio:** seguir operando en modo degradado (por ejemplo, en papel) mientras el sistema falla; se ensaya. **Recuperación ante desastres:** restaurar la tecnología (NIST SP 800-34). Se complementan con comunicación de crisis y ejercicios con revisión posterior.
    

**Cómo decidir en un escenario:** si se exige que la operación continúe aunque el sistema falle, elige el plan de continuidad con operación degradada ensayada. Si se pide un programa completo de resiliencia, elige la opción que integra continuidad, recuperación probada, comunicación y ejercicios.

**Errores frecuentes:** reducir la resiliencia a "tener copias"; medir el impacto solo con costos técnicos.

### **4.13 Buenas prácticas de protección**

**Lo que debes dominar:** parches, protección del usuario y copias con objetivos medibles.

**Conceptos clave:**

- **Gestión de parches (NIST SP 800-40 Rev. 4):** inventario y priorización por criticidad y exposición. Una falla crítica explotada en un equipo expuesto (VPN, firewall) se parchea en una ventana próxima tras una prueba básica; los sistemas sin soporte se reemplazan o aíslan.
    
- **Usuario final:** nada de software pirata, adjuntos inesperados ni operaciones sensibles en Wi-Fi pública sin VPN. El EDR es una capa más; no sustituye capacitación, parches, segmentación ni copias.
    
- **Copias de seguridad:** al menos una desconectada o inmutable y cifrada (regla 3-2-1: tres copias, dos medios, una fuera del sitio) y **pruebas periódicas de restauración**. Una copia no probada es una promesa, no una garantía.
    
- **RPO:** pérdida máxima de datos aceptable, medida en tiempo; fija la **frecuencia** de copias. **RTO:** tiempo máximo para volver a operar; fija la **velocidad** de restauración y se mide en pruebas.
    

Ejemplo de cálculo: si la última copia se hizo a las 12:00 y el incidente ocurre a las 17:40, se pierden hasta 5 horas y 40 minutos de datos. Con un RPO de 1 hora, las copias deben hacerse al menos cada hora (o con replicación continua).

**Errores frecuentes:** confundir RPO con RTO; dejar las copias montadas permanentemente; no probar nunca la restauración; eliminar capacitación porque "ya hay EDR".

### **4.14 Seguridad de red, aplicaciones, nube, bases de datos e IoT**

**Lo que debes dominar:** aplicar controles específicos por capa y entender el modelo de responsabilidad compartida.

**Conceptos clave:**

- **Red:** firewalls, detección, VPN, endurecimiento. Una **red plana** facilita el movimiento lateral; segmentar por funciones, filtrar entre segmentos y monitorear limita el impacto sin cortar lo legítimo.
    
- **Aplicaciones:** seguridad desde el diseño (modelado de amenazas, revisión de código, pruebas). Los secretos van en un gestor de secretos, nunca en el código, y se **rotan** si se expusieron; el análisis de dependencias en el pipeline detecta bibliotecas vulnerables. OWASP Top 10:2025 incluye control de acceso roto, configuración incorrecta, cadena de suministro e inyección.
    
- **Nube (responsabilidad compartida):** el proveedor asegura la nube (instalaciones, hardware, virtualización); el cliente asegura lo que pone en ella: datos, identidades, permisos, configuración, cifrado y registros. En IaaS el cliente también parchea el sistema operativo. Errores típicos: almacenamiento público, permisos de administrador en cuentas de servicio, registros desactivados, copias sin cifrar.
    
- **Bases de datos e IoT:** bases de datos con acceso controlado, cifrado, auditoría y sin exposición directa a internet; dispositivos IoT inventariados, sin credenciales de fábrica, en red propia y con firmware actualizado.
    

**Cómo decidir en un escenario:** si un problema en la nube surge de una configuración (permisos, visibilidad pública, registros), la responsabilidad es del cliente. Si hay movimiento lateral, segmentación. Si hay secretos en el repositorio, gestor de secretos más rotación.

**Errores frecuentes:** asumir que el proveedor configura tus permisos; borrar una clave del repositorio sin rotarla (sigue en el historial).

### **4.15 Proceso de respuesta ante incidentes**

**Lo que debes dominar:** el orden de las fases y la acción correcta en cada una.

**Conceptos clave:**

- **Preparación:** plan con roles, contactos, severidad, comunicación y manejo de evidencia. **Detección:** alertas, reportes y registros correlacionados.
    
- **Contención:** aislar equipos, bloquear cuentas y cerrar sesiones, preservando evidencia. **Erradicación:** eliminar la causa raíz.
    
- **Recuperación:** restaurar, validar integridad y vigilar recurrencia; restaurar antes de erradicar reactiva el incidente. **Lecciones aprendidas:** mejoras sin culpabilización simplista.
    
- NIST SP 800-61 Rev. 3 (abril de 2025) integra estas actividades en las funciones de CSF 2.0; el ciclo de fases sigue siendo útil para razonar escenarios.
    

**Cómo decidir en un escenario:** si el ransomware está confirmado y alguien quiere restaurar ya, la secuencia es aislar y bloquear, erradicar la causa raíz y luego restaurar validando integridad. Si el último incidente fue caótico, lo primero es el plan de respuesta. Si el caso ya se cerró, la etapa final es la revisión de lecciones aprendidas.

**Errores frecuentes:** reinstalar sin preservar evidencia; restaurar sin conocer el vector de entrada.

### **4.16 Ruta de estudio recomendada**

**Lo que debes dominar:** conectar causa, técnica, impacto y control.

**Conceptos clave:** se estudia en tres etapas (vocabulario, ataques y defensas, gestión organizacional). La relación más evaluada es esta:

|   |   |
|---|---|
|**Riesgo**|**Controles principales**|
|Phishing contra cuentas|Filtrado de correo, MFA (idealmente resistente a phishing), verificación por canal alterno, capacitación|
|Ransomware|Parches, copias desconectadas o inmutables, segmentación, bloqueo de macros, plan de respuesta|
|DDoS|Arquitectura con CDN o servicio de mitigación, escalamiento, procedimiento con el proveedor|
|Inyección SQL|Consultas parametrizadas, mínimo privilegio en la base de datos, errores genéricos|
|Hombre en el medio|TLS con validación de certificados, HSTS, VPN|
|Amenaza interna|Mínimo privilegio, separación de funciones, monitoreo, revocación oportuna|

**Errores frecuentes:** asignar a un riesgo el control de otro (por ejemplo, MFA contra DDoS).

### **4.17 Síntesis del dominio**

La ciberseguridad es gestión del riesgo digital y se construye por capas: prevención, detección, respuesta, recuperación y mejora continua. En el examen esta idea es transversal: las opciones que confían todo a una sola herramienta suelen ser distractores.

## **5. Notas de actualización respecto a la guía anterior**

La guía original es correcta en lo conceptual; esta versión precisa algunos puntos con las fuentes vigentes:

- **Wi-Fi.** La guía original presenta WPA, WPA2 y WPA3 como generaciones con "mejoras progresivas", lo que puede sugerir que WPA original es aceptable. WPA con TKIP es obsoleto: se recomienda WPA3 y, solo por compatibilidad, WPA2 con AES. La Wi-Fi Alliance indica que WPA3 es obligatorio para dispositivos Wi-Fi CERTIFIED.
    
- **Contraseñas.** Donde la guía original pide contraseñas "largas, únicas" y "políticas realistas", NIST SP 800-63B-4 (julio de 2025) concreta: mínimo 15 caracteres como factor único, sin reglas de composición, sin cambios periódicos forzados salvo compromiso y verificación contra listas de contraseñas filtradas.
    
- **Fatiga de MFA.** NIST SP 800-63B-4 declara inaceptable el modelo de solo aprobar una notificación; CISA recomienda la coincidencia de números como medida compensatoria y FIDO/WebAuthn como método resistente a phishing.
    
- **Respuesta ante incidentes.** Las fases de la guía original provienen de NIST SP 800-61 Rev. 2. La Rev. 3 (abril de 2025) la reemplaza y organiza la respuesta según las funciones de CSF 2.0; las fases siguen siendo útiles para razonar.
    
- **Clickjacking.** La guía original lo menciona sin desarrollarlo; aquí se añade su defensa principal (`frame-ancestors` de CSP), según OWASP y MDN.
    

## **6. Estrategia para el examen**

- **Requisito y restricciones.** Identifica lo que "se requiere" (impedir, detectar, atribuir, mantener la operación) y las condiciones (presupuesto, sin detener la operación, facilidad de uso). Un distractor típico cumple el requisito y viola una restricción.
    
- **Calificadores.** "MEJOR", "MÁS adecuado", "PRIMERO", "principal", "MENOR esfuerzo" o "MÁS rentable" cambian la respuesta. "PRIMERO" suele apuntar a contener, verificar o planificar; "principal", a la defensa de raíz (parametrizar, parchear).
    
- **Quién actúa.** Si la pregunta habla del empleado, la respuesta es una conducta; si habla de la organización, un control o un proceso.
    
- **Distractores típicos:** una sola herramienta como solución total, eliminar un control para añadir otro, destruir evidencia, culpar solo al usuario, ignorar activos, aplicar el control de otro riesgo.
    
- **Fase del incidente.** Muchas opciones son correctas, pero en otra fase.
    
- **Tiempo.** Tienes 60 minutos: responde primero lo seguro, marca lo dudoso y vuelve al final si la plataforma lo permite; no dejes preguntas sin responder.
    

## **7. Preguntas de práctica**

**1.** Un portal interno de nómina exige inicio de sesión y no aparece en buscadores. Un directivo afirma que, por eso, "está en la dark web". ¿Cómo se clasifica correctamente?

- a) Deep web: contenido no indexado y legítimo
    
- b) Es parte de la dark web, porque no aparece en buscadores públicos
    
- c) Es parte de la web superficial, porque se accede con un navegador común
    
- d) Es parte de la dark web solo si los empleados lo usan desde fuera de la oficina
    

**2.** Un técnico descarga un instalador desde un espejo alternativo. El fabricante publica en su sitio oficial el hash SHA-256 de cada versión. ¿Qué debe hacer antes de instalar?

- a) Ejecutar el instalador en un equipo de producción y revisar si aparecen alertas
    
- b) Confiar en el archivo porque el espejo usa HTTPS con un certificado válido, lo que prueba que es el original
    
- c) Calcular el SHA-256 del archivo descargado y compararlo con el valor publicado en el sitio oficial
    
- d) Cifrar el instalador con AES antes de copiarlo a los servidores
    

**3.** Un empleado instala un "optimizador gratuito de memoria" visto en un anuncio. Funciona, pero también abre una conexión de control remoto hacia un servidor externo. ¿Qué tipo de malware es?

- a) Gusano
    
- b) Troyano
    
- c) Virus de macro
    
- d) Adware
    

**4.** Una pyme respalda cada noche su servidor en un disco externo siempre conectado a él. Quiere que una falla, un ransomware o un incendio no eliminen a la vez datos y copias. ¿Qué esquema responde MEJOR?

- a) Hacer la copia dos veces por noche en el mismo disco externo
    
- b) Cambiar el disco externo por uno de mayor capacidad y velocidad
    
- c) Cifrar el disco externo con una clave robusta y dejarlo conectado para que la copia siga siendo automática
    
- d) Copias en medios distintos, una fuera de la oficina y desconectada, con restauración probada
    

**5.** ¿Cuál de estas combinaciones constituye realmente autenticación multifactor?

- a) Contraseña y un PIN de cuatro dígitos
    
- b) Contraseña y un código de una aplicación del teléfono registrado
    
- c) Contraseña y una pregunta sobre el nombre de la primera mascota del usuario
    
- d) Dos contraseñas distintas solicitadas en pantallas consecutivas
    

**6.** Un sistema se respalda a las 00:00, 06:00, 12:00 y 18:00. Un fallo destruye la base de datos a las 17:40 y se restaura la última copia. El RPO definido es de dos horas. ¿Qué conclusión es correcta?

- a) Se perdieron hasta 5 h 40 min; el RPO no se cumple
    
- b) Se perdieron 20 minutos de datos, porque faltaban 20 minutos para la copia de las 18:00
    
- c) El RPO se cumple porque la restauración tardó menos de dos horas
    
- d) Se perdieron 6 horas exactas, y debe ajustarse el RTO, porque el RPO mide cuánto tarda la restauración
    

**7.** Se confirma que la cuenta de correo de una analista fue tomada y envía phishing a otros empleados desde hace 30 minutos. ¿Qué corresponde hacer PRIMERO?

- a) Escribir a todos los empleados para que revisen sus bandejas y luego decidir qué hacer con la cuenta
    
- b) Reinstalar el sistema operativo del portátil de la analista
    
- c) Iniciar la revisión de lecciones aprendidas con el área de compras
    
- d) Bloquear la cuenta y cerrar sus sesiones, preservando los registros
    

**8.** Una empresa usa máquinas virtuales de un proveedor de nube (IaaS) cuyo sistema operativo lleva tres meses sin parches críticos. El jefe de proyecto supone que el proveedor los aplica. ¿Qué es correcto?

- a) El proveedor parchea el sistema operativo invitado porque es dueño del hardware
    
- b) Nadie es responsable hasta que se firme un contrato adicional de soporte
    
- c) En IaaS, el cliente parchea el sistema operativo de sus máquinas
    
- d) Basta con activar el cifrado de los discos para cubrir los parches pendientes
    

**9.** Una plataforma guarda las contraseñas cifradas con AES y la clave está en el mismo servidor. Se requiere que una filtración de base de datos y servidor no permita recuperar las contraseñas. ¿Qué cambio es el MÁS adecuado?

- a) Cambiar AES por un algoritmo de cifrado propietario menos conocido
    
- b) Guardarlas como hash con sal usando Argon2id
    
- c) Mover la clave AES a otra carpeta del mismo servidor
    
- d) Codificar las contraseñas en Base64 además de cifrarlas con AES
    

**10.** Una tienda en línea usa HTTPS, pero clientes en Wi-Fi públicas escriben la dirección sin "https://" y la primera solicitud viaja sin cifrar, lo que permite redirigirlos. ¿Qué control reduce MEJOR este riesgo?

- a) Publicar un aviso que pida verificar el candado y la dirección completa en cada visita antes de iniciar sesión
    
- b) Cambiar a un certificado de validación extendida, que obliga al navegador a cifrar desde la primera solicitud
    
- c) Bloquear el acceso al sitio desde redes Wi-Fi públicas
    
- d) Configurar la cabecera Strict-Transport-Security e incluir el dominio en la lista de precarga de HSTS
    

## **8. Respuestas comentadas**

**1. Respuesta: a.** La deep web es el contenido no indexado (intranets, portales con inicio de sesión) y es legítima. b confunde deep web con dark web, que requiere herramientas como Tor. c es falsa: el portal no es público ni indexado. d inventa un criterio de ubicación.

**2. Respuesta: c.** Comparar el hash con el publicado en el canal oficial verifica la integridad. a ejecuta un archivo no verificado en producción. b es falsa: HTTPS protege la descarga desde el espejo, pero no prueba que el archivo sea el original. d protege la confidencialidad, no verifica nada.

**3. Respuesta: b.** El troyano aparenta ser útil para que el usuario lo instale y oculta una función maliciosa. a: el gusano se propaga solo. c requiere un documento con macros. d se limita a publicidad.

**4. Respuesta: d.** Varias copias en medios distintos, una fuera del sitio y desconectada o inmutable, con restauración probada, cubren falla, ransomware e incendio. a y b mantienen todo en el mismo lugar. c sigue conectada, así que el ransomware puede cifrarla, y un incendio la destruye.

**5. Respuesta: b.** Contraseña (algo que sabes) más código del teléfono registrado (algo que tienes) son categorías distintas. a, c y d combinan dos factores de conocimiento; no son MFA.

**6. Respuesta: a.** La última copia es la de las 12:00; hasta las 17:40 se pierden 5 h 40 min, más que el RPO de 2 h, así que hay que aumentar la frecuencia o replicar. b usa una copia de las 18:00 que no existió. c confunde RPO con RTO. d calcula mal e invierte las definiciones.

**7. Respuesta: d.** Es la contención: detiene el envío y expulsa al atacante, conservando evidencia. a retrasa la contención; el aviso a los empleados va después o en paralelo. b destruye evidencia y no actúa sobre la cuenta, que está en el servicio de correo. c corresponde al cierre.

**8. Respuesta: c.** En IaaS el cliente parchea el sistema operativo invitado y sus aplicaciones. a atribuye al proveedor una tarea del cliente. b es falsa: el modelo ya define la responsabilidad. d confunde controles: el cifrado no corrige vulnerabilidades.

**9. Respuesta: b.** Un hash con sal es de una vía, y Argon2id encarece los intentos de adivinar; ni con la base de datos se recupera el texto original. a contradice el principio de Kerckhoffs. c deja la clave en el servidor comprometido. d agrega una codificación reversible sin valor de seguridad.

**10. Respuesta: d.** HSTS obliga al navegador a usar HTTPS y no permite saltarse errores de certificado; la precarga cubre incluso la primera visita. a depende de la atención del usuario. b es falsa: ningún tipo de certificado protege una primera solicitud sin cifrar, y DV, OV y EV ofrecen la misma protección técnica. c es desproporcionada y no resuelve la causa.

## **9. Plan de estudio sugerido**

Plan orientativo de cuatro semanas, con unas cinco horas semanales; ajústalo a tu disponibilidad.

|   |   |   |
|---|---|---|
|**Semana**|**Contenido**|**Actividad**|
|1|4.1 a 4.4|Analiza diez noticias de incidentes: activo, amenaza, vulnerabilidad, principio CIA y control|
|2|4.5 a 4.7|Tabla ataque–señal–control; ejecuta los ejemplos de código; lee las hojas de OWASP citadas|
|3|4.8 a 4.14|Política de contraseñas según NIST SP 800-63B-4; RPO y RTO de tres sistemas; responsabilidad compartida|
|4|4.15 a 4.17, 6 y repaso|Fases de respuesta en tres casos; preguntas de práctica; simulador y repaso de temas débiles|

## **10. Lista de verificación antes del examen**

- Distingo los tres marcos de seguridad e identifico el principio CIA afectado en cada incidente.
    
- Diferencio amenaza, vulnerabilidad, explotación y ataque, y priorizo por exposición y explotación activa.
    
- Reconozco virus, gusano, troyano, ransomware, spyware, keylogger, adware y botnet por su comportamiento.
    
- Sé cómo verificar por un canal alterno y cómo diferenciar phishing, spear phishing, BEC y pharming.
    
- Asocio DDoS, hombre en el medio, inyección SQL, desbordamiento de búfer y clickjacking con su defensa principal.
    
- Distingo autenticación de autorización, sé qué MFA resiste phishing y conozco NIST SP 800-63B-4.
    
- Diferencio deep web y dark web, y sé por qué WEP y WPA están obsoletos.
    
- Distingo RPO de RTO y sé por qué las copias deben estar desconectadas o ser inmutables y probarse.
    
- Explico la responsabilidad compartida en la nube y el valor de la segmentación.
    
- Ordeno las fases de respuesta ante incidentes y sé qué hacer en cada una.
    

## **11. Referencias oficiales**

- NIST CSF 2.0 (documento completo): [https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf)
    
- NIST SP 800-61 Rev. 3, recomendaciones de respuesta ante incidentes: [https://csrc.nist.gov/pubs/sp/800/61/r3/final](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
    
- NIST SP 800-63B-4, autenticación y gestión de autenticadores: [https://csrc.nist.gov/pubs/sp/800/63/b/4/final](https://csrc.nist.gov/pubs/sp/800/63/b/4/final)
    
- NIST SP 800-40 Rev. 4, gestión de parches: [https://csrc.nist.gov/pubs/sp/800/40/r4/final](https://csrc.nist.gov/pubs/sp/800/40/r4/final)
    
- NIST SP 800-34 Rev. 1, planes de contingencia: [https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
    
- NIST SP 800-153, seguridad de redes inalámbricas: [https://csrc.nist.gov/pubs/sp/800/153/final](https://csrc.nist.gov/pubs/sp/800/153/final)
    
- FIPS 197, Advanced Encryption Standard (AES): [https://csrc.nist.gov/pubs/fips/197/final](https://csrc.nist.gov/pubs/fips/197/final)
    
- CISA, #StopRansomware Guide: [https://www.cisa.gov/stopransomware/ransomware-guide](https://www.cisa.gov/stopransomware/ransomware-guide)
    
- CISA, autenticación multifactor: [https://www.cisa.gov/topics/cybersecurity-best-practices/multifactor-authentication](https://www.cisa.gov/topics/cybersecurity-best-practices/multifactor-authentication)
    
- CISA, Implementing Phishing-Resistant MFA: [https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf)
    
- OWASP Top 10:2025: [https://top10.owasp.org/2025/](https://top10.owasp.org/2025/)
    
- OWASP, prevención de inyección SQL: [https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
    
- OWASP, defensa contra clickjacking: [https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html)
    
- OWASP, almacenamiento de contraseñas: [https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
    
- OWASP, gestión de secretos: [https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
    
- MITRE CWE-120, desbordamiento clásico de búfer: [https://cwe.mitre.org/data/definitions/120.html](https://cwe.mitre.org/data/definitions/120.html)
    
- MDN, CSP frame-ancestors: [https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
    
- MDN, Strict-Transport-Security: [https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
    
- AWS, modelo de responsabilidad compartida: [https://aws.amazon.com/compliance/shared-responsibility-model/](https://aws.amazon.com/compliance/shared-responsibility-model/)
    
- Wi-Fi Alliance, seguridad Wi-Fi: [https://www.wi-fi.org/discover-wi-fi/security](https://www.wi-fi.org/discover-wi-fi/security)
    
- FIDO Alliance, passkeys: [https://fidoalliance.org/passkeys/](https://fidoalliance.org/passkeys/)