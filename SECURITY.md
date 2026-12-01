# Política de seguridad

## Versiones con soporte
Solo la última versión publicada en [Releases](../../releases) recibe correcciones. Es una beta: antes de reportar, comprueba que el problema sigue en esa versión.

## Cómo reportar una vulnerabilidad
**No abras un issue público.** Usa el reporte privado de GitHub:

1. Entra en la pestaña **Security** de este repositorio.
2. Pulsa **Report a vulnerability**.
3. Describe el problema, la versión afectada y, si puedes, cómo reproducirlo. No incluyas tus coordenadas, claves ni direcciones de red.

Se intentará responder dentro de una semana. Si se confirma, se publicará una versión corregida y se te dará crédito en las notas, salvo que prefieras quedar en el anonimato.

## Qué hace ObservatorIA en tu equipo
Para que puedas valorar los riesgos:
- Se instala en tu carpeta de usuario y **no pide permisos de administrador**. No está firmado.
- El agente escucha solo en tu propio PC (`127.0.0.1`), salvo que tú lo cambies. Fuera de él exige una clave (token); úsalo solo por VPN.
- Se comunica con N.I.N.A. (Advanced API), PHD2 y los equipos ASCOM que configures. La Advanced API, PHD2 y Alpaca **no tienen contraseña**: no expongas sus puertos a Internet.
- Consulta el pronóstico en Open-Meteo y 7Timer!, con coordenadas redondeadas. No tiene telemetría ni busca actualizaciones.
- Lo que Claude consulta se envía a Claude como parte de tu conversación.
- Escribe en su carpeta de datos, en `%LOCALAPPDATA%`. Solo si lo confirmas, agrega una entrada en la configuración de Claude Desktop (con respaldo) y crea una tarea programada de tu usuario.
- Puede accionar equipo **solo** si enciendes esa acción y la aceptas en la ventana de confirmación. Lleva un registro de lo que se pidió y se hizo.
- **No es un sistema de seguridad** del observatorio.

Verifica siempre el instalador con el SHA-256 publicado en las notas de cada versión.
