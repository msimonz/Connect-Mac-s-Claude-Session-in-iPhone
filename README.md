# Acceso remoto a Claude Code en macOS desde iPhone

## 1. Objetivo

Esta guía documenta cómo dejar una sesión de **Claude Code**
ejecutándose en un MacBook Air y acceder a **la misma sesión de
terminal** tanto desde el propio Mac como desde un iPhone.

La solución utiliza:

-   **SSH / Remote Login de macOS** para acceder a la terminal del Mac.
-   **Tailscale** para conectarse de forma privada al Mac desde Internet
    sin publicar el puerto SSH.
-   **Termius** en el iPhone como cliente SSH.
-   **tmux** para mantener una terminal persistente.
-   **Claude Code** ejecutándose dentro de la sesión de tmux.

El resultado es:

``` text
                    ┌─────────────────────┐
                    │     MacBook Air     │
                    │                     │
                    │  tmux: "claude"     │
                    │       │             │
                    │       └── Claude    │
                    │           Code      │
                    └─────────┬───────────┘
                              │
                    SSH puerto 22
                              │
                         Tailscale
                              │
                    ┌─────────▼───────────┐
                    │       iPhone        │
                    │      Termius        │
                    └─────────────────────┘
```

La sesión de Claude realmente se ejecuta **en el Mac**. El iPhone
simplemente se conecta remotamente a ella.

------------------------------------------------------------------------

## 2. Ventaja de usar tmux

Una conexión SSH normal crea una terminal nueva. Si Claude se ejecuta
directamente en una ventana normal de Terminal y esa terminal se cierra,
el proceso puede terminar.

`tmux` crea una sesión de terminal persistente.

Esto permite:

1.  Abrir Claude Code en el Mac.
2.  Dejarlo ejecutándose dentro de tmux.
3.  Desconectarse de la sesión.
4.  Cerrar la aplicación Terminal.
5.  Conectarse posteriormente desde el iPhone.
6.  Recuperar exactamente la misma sesión.
7.  Volver a abrirla posteriormente desde el Mac.

Por ejemplo:

``` text
Mac Terminal ──────┐
                   │
                   ▼
             tmux "claude"
                   │
                   ▼
              Claude Code
                   ▲
                   │
iPhone/Termius ────┘
```

------------------------------------------------------------------------

# 3. Habilitar SSH en macOS

macOS incluye un servidor SSH. No es necesario instalar OpenSSH
manualmente.

Ir a:

**System Settings → General → Sharing**

Localizar:

**Remote Login**

y activarlo.

No es necesario habilitar:

-   Screen Sharing
-   Remote Management
-   Remote Apple Events

Para este procedimiento solamente necesitamos **Remote Login**.

En las opciones de Remote Login se puede definir qué usuarios tienen
permitido conectarse.

Es recomendable permitir únicamente el usuario que realmente se
utilizará.

------------------------------------------------------------------------

# 4. Identificar el usuario del Mac

Abrir Terminal en macOS y ejecutar:

``` bash
whoami
```

Ejemplo:

``` text
simonmarquez
```

También se puede consultar mediante:

``` bash
echo $USER
```

El resultado es el nombre que posteriormente se utilizará como:

``` text
Username
```

en Termius y en los comandos SSH.

Ejemplo:

``` bash
ssh simonmarquez@100.x.x.x
```

> La contraseña solicitada por SSH normalmente corresponde a la
> contraseña de la cuenta local de macOS autorizada para Remote Login.
> No debe confundirse necesariamente con la contraseña del Apple ID.

------------------------------------------------------------------------

# 5. Por qué utilizar Tailscale

Si el iPhone y el Mac están en redes diferentes, no es recomendable
publicar directamente el puerto TCP/22 del Mac hacia Internet.

Tailscale crea una red privada entre los dispositivos.

Cada dispositivo obtiene una dirección del estilo:

``` text
100.x.x.x
```

Así, el iPhone puede alcanzar directamente al Mac aunque:

-   el iPhone esté utilizando 4G/5G;
-   el Mac esté detrás de NAT;
-   no exista una IP pública dedicada;
-   ambos estén en Wi-Fi diferentes.

No es necesario configurar port forwarding del puerto 22 en el router.

------------------------------------------------------------------------

# 6. Instalar Tailscale

Instalar Tailscale en:

1.  MacBook Air.
2.  iPhone.

Iniciar sesión en ambos dispositivos utilizando la cuenta
correspondiente al mismo entorno de Tailscale.

Una vez conectado el Mac, obtener su dirección IPv4 de Tailscale.

En Terminal:

``` bash
tailscale ip -4
```

Ejemplo:

``` text
100.84.21.17
```

Esta es la dirección que se utilizará para SSH.

También se puede revisar el estado:

``` bash
tailscale status
```

------------------------------------------------------------------------

# 7. Probar SSH

Con Remote Login habilitado y Tailscale activo, la conexión tendrá la
forma:

``` bash
ssh USUARIO@IP_TAILSCALE
```

Ejemplo:

``` bash
ssh simonmarquez@100.84.21.17
```

El puerto SSH estándar es:

``` text
22
```

Por tanto, conceptualmente:

``` text
Host:     100.84.21.17
Port:     22
Username: simonmarquez
Password: contraseña local del usuario de macOS
```

------------------------------------------------------------------------

# 8. Configurar Termius en el iPhone

Instalar Termius en el iPhone y crear un nuevo Host.

Configurar:

``` text
Address:  IP Tailscale del Mac
Port:     22
Username: usuario obtenido con whoami
Password: contraseña local del Mac
```

Ejemplo:

``` text
Address:  100.84.21.17
Port:     22
Username: simonmarquez
Password: ********
```

Conectarse al Host.

Una vez autenticado, los comandos ejecutados en Termius realmente se
estarán ejecutando **en el MacBook**.

Se puede comprobar con:

``` bash
hostname
```

``` bash
whoami
```

``` bash
pwd
```

------------------------------------------------------------------------

# 9. Instalar tmux en el Mac

Si Homebrew ya está instalado:

``` bash
brew install tmux
```

Comprobar:

``` bash
tmux -V
```

El resultado debería indicar la versión instalada, por ejemplo:

``` text
tmux 3.x
```

------------------------------------------------------------------------

# 10. Crear una sesión persistente para Claude

Crear una sesión llamada `claude`:

``` bash
tmux new -s claude
```

Ahora la terminal se encuentra dentro de tmux.

Moverse al proyecto:

``` bash
cd /ruta/al/proyecto
```

Por ejemplo:

``` bash
cd ~/Documents/mi-proyecto
```

Ejecutar Claude Code:

``` bash
claude
```

La estructura ahora es:

``` text
tmux
└── sesión: claude
    └── shell
        └── Claude Code
```

------------------------------------------------------------------------

# 11. Desconectarse de tmux SIN cerrar Claude

Esta es una de las operaciones más importantes.

Dentro de tmux presionar:

``` text
Ctrl + B
```

soltar ambas teclas y posteriormente presionar:

``` text
D
```

Es decir:

``` text
Ctrl+B
D
```

No se escriben estas letras como un comando.

Es una combinación de teclas.

Después debería aparecer algo similar a:

``` text
[detached from claude]
```

**Detach no significa cerrar.**

Claude continúa ejecutándose dentro de tmux.

------------------------------------------------------------------------

# 12. ¿Puedo cerrar Terminal del Mac?

Sí.

Después de hacer detach:

``` text
Ctrl+B
D
```

se puede cerrar completamente la ventana o aplicación Terminal.

La sesión `tmux` continuará ejecutándose en el Mac.

Para verificarlo posteriormente:

``` bash
tmux ls
```

Ejemplo:

``` text
claude: 1 windows (created Sat Aug 22 12:30:00 2026)
```

Esto significa que la sesión continúa disponible.

------------------------------------------------------------------------

# 13. Recuperar Claude desde el Mac

Abrir nuevamente Terminal y ejecutar:

``` bash
tmux attach -t claude
```

También se puede utilizar:

``` bash
tmux a -t claude
```

Se volverá exactamente a la sesión donde estaba ejecutándose Claude.

------------------------------------------------------------------------

# 14. Recuperar la misma sesión desde el iPhone

Abrir Termius.

Conectarse al Mac mediante Tailscale/SSH.

Después:

``` bash
tmux ls
```

Localizar:

``` text
claude
```

y conectarse:

``` bash
tmux attach -t claude
```

Ahora el iPhone estará mostrando **la misma sesión de Claude Code** que
se creó originalmente en el Mac.

No se está creando otra instancia de Claude.

Se está adjuntando el terminal del iPhone a la sesión existente.

------------------------------------------------------------------------

# 15. Mac e iPhone conectados simultáneamente

tmux permite que más de un cliente se adjunte a la misma sesión.

Por tanto, se puede tener:

``` text
Terminal del Mac
       │
       ├──────────────┐
       ▼              │
  tmux claude         │
       ▲              │
       │              │
Termius iPhone ───────┘
```

Los dos clientes estarán viendo la misma sesión.

Si se escribe desde el iPhone, el cambio aparecerá también en el
terminal del Mac.

Si Claude genera una respuesta, ambos clientes podrán verla.

------------------------------------------------------------------------

# 16. Comandos principales de tmux

## Crear una sesión

``` bash
tmux new -s claude
```

## Ver sesiones existentes

``` bash
tmux ls
```

## Entrar a la sesión

``` bash
tmux attach -t claude
```

Forma abreviada:

``` bash
tmux a -t claude
```

## Salir temporalmente sin cerrar la sesión

Dentro de tmux:

``` text
Ctrl+B
D
```

## Terminar deliberadamente una sesión

Solo cuando realmente se quiera destruir:

``` bash
tmux kill-session -t claude
```

**No ejecutar este comando si se desea conservar Claude ejecutándose.**

------------------------------------------------------------------------

# 17. Flujo de trabajo recomendado

## Al comenzar a trabajar

En el Mac:

``` bash
cd ~/ruta/proyecto
tmux new -s claude
claude
```

Trabajar normalmente.

## Cuando se quiera cerrar Terminal

Hacer:

``` text
Ctrl+B
D
```

Después cerrar Terminal.

## Desde el iPhone

Abrir Termius y conectarse al Mac.

Después:

``` bash
tmux attach -t claude
```

Continuar trabajando.

## Al terminar en el iPhone

Hacer:

``` text
Ctrl+B
D
```

Cerrar la conexión SSH/Termius.

Claude seguirá disponible en el Mac.

## Volver desde el Mac

``` bash
tmux attach -t claude
```

------------------------------------------------------------------------

# 18. Qué ocurre si se pierde Internet

Si el iPhone pierde Internet o Termius se desconecta, la conexión SSH
desaparece, pero la sesión tmux permanece en el Mac.

Por ejemplo:

``` text
Claude Code
    │
   tmux
    │
    ├── SSH ← conexión perdida
    │
    X
```

Claude no depende de que Termius permanezca conectado.

Cuando vuelva Internet:

``` bash
ssh usuario@IP_TAILSCALE
```

y:

``` bash
tmux attach -t claude
```

------------------------------------------------------------------------

# 19. Qué ocurre si se cierra Termius

No hay problema.

Termius es únicamente el cliente SSH.

Mientras Claude esté ejecutándose dentro de tmux:

``` text
Cerrar Termius
      │
      X
      │
    SSH
      │
     tmux  ← SIGUE VIVO
      │
    Claude ← SIGUE VIVO
```

Al volver a Termius:

``` bash
tmux attach -t claude
```

------------------------------------------------------------------------

# 20. Qué ocurre si se cierra Terminal en macOS

Tampoco hay problema si Claude está correctamente dentro de tmux.

Se recomienda hacer primero:

``` text
Ctrl+B
D
```

y después cerrar Terminal.

Posteriormente:

``` bash
tmux ls
```

debe seguir mostrando la sesión.

------------------------------------------------------------------------

# 21. Qué ocurre si el Mac se reinicia o apaga

Aquí existe una diferencia importante.

`tmux` mantiene las sesiones mientras el sistema operativo continúa
funcionando.

Un reinicio/apagado normalmente termina los procesos y las sesiones
tmux.

Por tanto:

``` text
Cerrar Terminal       → tmux continúa
Cerrar SSH            → tmux continúa
Cerrar Termius        → tmux continúa
Perder Internet       → tmux continúa
Reiniciar el Mac      → tmux termina
Apagar el Mac         → tmux termina
```

No debe confundirse persistencia de terminal con persistencia frente a
reinicios del sistema operativo.

------------------------------------------------------------------------

# 22. Suspensión del MacBook

Para conectarse desde el iPhone, el Mac debe estar encendido y accesible
por red.

Si el Mac entra en un estado de suspensión profunda en el que deja de
mantener conectividad, Tailscale/SSH podrían dejar de estar disponibles
temporalmente.

Esto es especialmente importante con un portátil.

Si se pretende utilizar el Mac como equipo remoto durante períodos
prolongados, conviene revisar las opciones de energía de macOS y, cuando
sea apropiado, mantenerlo conectado a corriente.

No es recomendable deshabilitar indiscriminadamente todas las funciones
de suspensión sin considerar consumo, temperatura y seguridad física del
equipo.

------------------------------------------------------------------------

# 23. Diagnóstico

## Verificar usuario

``` bash
whoami
```

## Verificar Tailscale

``` bash
tailscale status
```

## Obtener IP Tailscale

``` bash
tailscale ip -4
```

## Verificar sesiones tmux

``` bash
tmux ls
```

## Verificar SSH en macOS

Se puede consultar:

``` bash
sudo systemsetup -getremotelogin
```

Si está habilitado debería indicar:

``` text
Remote Login: On
```

También se puede comprobar el puerto 22:

``` bash
sudo lsof -nP -iTCP:22 -sTCP:LISTEN
```

------------------------------------------------------------------------

# 24. Problema: Termius no conecta

Revisar en este orden:

### 1. Tailscale está conectado en el Mac

``` bash
tailscale status
```

### 2. Tailscale está conectado en el iPhone

Abrir la aplicación Tailscale y comprobar el estado.

### 3. Se está utilizando la IP correcta

En el Mac:

``` bash
tailscale ip -4
```

### 4. Remote Login está habilitado

Ir a:

``` text
System Settings
→ General
→ Sharing
→ Remote Login
```

Debe estar activado.

### 5. Usuario correcto

``` bash
whoami
```

### 6. Puerto

``` text
22
```

------------------------------------------------------------------------

# 25. Problema: tmux dice que no existen sesiones

Si:

``` bash
tmux ls
```

devuelve algo como:

``` text
no server running
```

la sesión ya no existe.

Posibles razones:

-   se ejecutó `exit` dentro de la última shell;
-   Claude terminó y posteriormente se cerró la shell;
-   se ejecutó `tmux kill-session`;
-   el Mac fue reiniciado;
-   el Mac fue apagado.

Crear nuevamente:

``` bash
tmux new -s claude
```

------------------------------------------------------------------------

# 26. Problema: la sesión ya aparece attached

Si tmux indica que la sesión está adjunta en otro terminal, se puede
adjuntar igualmente desde otro cliente:

``` bash
tmux attach -t claude
```

Si se quiere desconectar al cliente anterior y quedarse únicamente con
el actual:

``` bash
tmux attach -d -t claude
```

El parámetro:

``` text
-d
```

hace detach de los otros clientes antes de adjuntar el actual.

Para el caso Mac + iPhone simultáneamente, normalmente **no es necesario
utilizar `-d`**.

------------------------------------------------------------------------

# 27. Varias sesiones de Claude

Se pueden crear sesiones independientes para diferentes proyectos.

Ejemplo:

``` bash
tmux new -s proyecto-api
```

Otra:

``` bash
tmux new -s kubernetes
```

Otra:

``` bash
tmux new -s terraform
```

Consultar:

``` bash
tmux ls
```

Ejemplo:

``` text
proyecto-api: 1 windows
kubernetes: 1 windows
terraform: 1 windows
```

Entrar a una concreta:

``` bash
tmux attach -t kubernetes
```

Esto es útil para mantener contextos/procesos separados.

------------------------------------------------------------------------

# 28. Seguridad

## No publicar SSH directamente a Internet

Evitar configurar en el router algo como:

``` text
Internet TCP/22 → Mac TCP/22
```

si no existe una razón específica y controles adicionales.

Con Tailscale no es necesario hacerlo.

## Restringir Remote Login

En:

``` text
System Settings
→ General
→ Sharing
→ Remote Login
```

permitir únicamente los usuarios que realmente necesiten SSH.

## No compartir credenciales

Nunca guardar en documentación pública:

-   contraseña del Mac;
-   credenciales de Tailscale;
-   claves privadas SSH;
-   tokens de Claude;
-   API keys;
-   secretos de proyectos.

Este README deliberadamente utiliza valores de ejemplo.

------------------------------------------------------------------------

# 29. Mejora recomendada: autenticación SSH mediante claves

Aunque inicialmente puede utilizarse contraseña, para uso frecuente es
recomendable estudiar autenticación mediante claves SSH.

Conceptualmente:

``` text
iPhone
  │
  │ clave SSH
  ▼
MacBook
```

Esto evita depender de introducir la contraseña de la cuenta en cada
conexión y permite una configuración de autenticación más robusta cuando
se administra correctamente.

La clave privada debe permanecer protegida en el dispositivo cliente y
nunca debe publicarse en repositorios.

------------------------------------------------------------------------

# 30. Resumen rápido

Configuración inicial:

``` bash
# Obtener usuario
whoami

# Obtener IP de Tailscale
tailscale ip -4

# Instalar tmux
brew install tmux

# Crear sesión
tmux new -s claude

# Dentro de tmux
cd ~/ruta/proyecto
claude
```

Separarse de la sesión sin cerrarla:

``` text
Ctrl+B
D
```

Desde el iPhone:

``` bash
ssh USUARIO@IP_TAILSCALE
tmux attach -t claude
```

Desde el Mac posteriormente:

``` bash
tmux attach -t claude
```

Ver sesiones:

``` bash
tmux ls
```

------------------------------------------------------------------------

# 31. Arquitectura final

``` text
┌─────────────────────────────────────────────────────────┐
│                       MacBook Air                       │
│                                                         │
│   macOS Remote Login / SSH                              │
│            │                                            │
│            ▼                                            │
│       ┌──────────┐                                      │
│       │   tmux   │  sesión: claude                      │
│       └────┬─────┘                                      │
│            │                                            │
│            ▼                                            │
│      ┌─────────────┐                                    │
│      │ Claude Code │                                    │
│      └─────────────┘                                    │
│                                                         │
└───────────────▲────────────────────────▲────────────────┘
                │                        │
          Terminal local           SSH TCP/22
                                         │
                                    Tailscale
                                         │
                                         ▼
                                  ┌─────────────┐
                                  │   iPhone    │
                                  │   Termius   │
                                  └─────────────┘
```

## Resultado

Con esta configuración:

-   Claude Code se ejecuta físicamente en el MacBook.
-   tmux mantiene viva la sesión aunque se cierre Terminal o SSH.
-   Tailscale proporciona conectividad privada entre iPhone y Mac.
-   Termius proporciona la terminal SSH desde el iPhone.
-   Mac e iPhone pueden adjuntarse a la misma sesión tmux.
-   No es necesario publicar el puerto SSH del Mac en Internet.
-   Se puede comenzar a trabajar en el Mac y continuar desde el iPhone
    sin crear una sesión nueva de terminal.

------------------------------------------------------------------------

## Cheat sheet

``` bash
# Usuario del Mac
whoami

# IP privada Tailscale
tailscale ip -4

# Estado de Tailscale
tailscale status

# Crear sesión tmux
tmux new -s claude

# Listar sesiones
tmux ls

# Recuperar Claude
tmux attach -t claude

# Recuperar y expulsar otro cliente
tmux attach -d -t claude

# Destruir sesión (solo deliberadamente)
tmux kill-session -t claude
```

Dentro de tmux:

``` text
Ctrl+B, después D = detach
```

**Regla clave:** `detach` conserva la sesión; `kill`, `exit` de la
última shell, apagar o reiniciar el Mac pueden terminarla.
