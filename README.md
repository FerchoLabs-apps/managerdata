<img src="icono.png" alt="" width="96">

# Manager Data

Mira cuántos datos gasta tu teléfono, cada aplicación y cada línea, y cuántos minutos llevas en llamadas. Gratis, para Android 12 o más nuevo.

Nació porque la aplicación que usaba para medir mis datos se cerraba a cada rato. Manager Data no deja ningún servicio abierto: lee lo que Android ya cuenta y se vuelve a cerrar.

[Ver la página con capturas](https://fercholabs-apps.github.io/managerdata/)

## Qué hace

- Datos móviles y Wi-Fi de cada aplicación: hoy, en el ciclo, en 7 o en 30 días.
- Chip y eSIM por separado, cada uno con su límite, su día de corte y sus avisos.
- Cuánto puedes usar por día y con cuánto cerrarás el ciclo.
- Avisos al 75 %, al 90 % y al llegar al límite, y un límite diario opcional.
- Una barra fija en las notificaciones y los datos usados junto a la hora.
- Minutos de llamadas: salientes, entrantes, por contacto y según tu plan (otras operadoras, internacionales y tu misma operadora).
- Historial por día y por hora.
- Aplicaciones con datos gratis que no descuentan, y el roaming aparte.
- Widget para la pantalla de inicio.

## Instalar

1. Baja `ManagerData.apk` de la [última versión](https://github.com/FerchoLabs-apps/managerdata/releases/latest) y ábrelo en tu teléfono.
2. Play Protect puede avisar, porque la aplicación no está en Play Store. Toca **Más detalles** y luego **Instalar de todas formas**.
3. Al abrirla, activa Manager Data en **Acceso a datos de uso**. Si el interruptor sale gris, ve a Ajustes, Apps, Manager Data, menú ⋮ y toca **Permitir ajustes restringidos**.
4. En **Mi plan**, escribe tus datos, tus minutos y tu día de corte.

## Modo exacto por línea

Android no les dice a las aplicaciones normales cuánto gastó cada línea. Por eso Manager Data anota cada 15 minutos qué línea da los datos y separa el consumo desde que lo activas.

Si quieres que Android entregue el consumo de cada línea, también el anterior, conecta el teléfono a una computadora con la depuración USB activada y ejecuta una vez:

```
adb shell appops set com.midatamanager READ_DEVICE_IDENTIFIERS allow
```

Ese permiso deja que la aplicación lea el identificador de tus líneas. Solo lo usa para consultar el consumo y no lo guarda. Para quitarlo, repite el comando con `default` en lugar de `allow`.

## Bueno saberlo

- El conteo es el de tu teléfono. El de tu operadora puede ser un poco distinto.
- Los contactos de tu misma operadora los marcas tú: Android no dice de qué operadora es cada número.
- Los minutos internacionales y los números gratuitos se reconocen con las reglas de Ecuador (+593, 911, 1700 y 1800).
- Android guarda el detalle unos 3 meses y las últimas 500 llamadas de cada línea.

## Privacidad

No tiene permiso de internet, así que no puede enviar tus datos a ningún sitio. Solo necesita **Acceso a datos de uso**. Son opcionales los permisos de Teléfono (separar tus líneas), Registro de llamadas (sumar los minutos) y Notificaciones (avisos y barra).

## Invítame un café

Manager Data es gratis, sin publicidad y sin funciones de pago. Si te sirvió y quieres colaborar, puedes [☕ invitarme un café en Ko-fi](https://ko-fi.com/slidertool). Es opcional: la aplicación funciona igual.

## English

See how much data your phone, each app and each SIM use, and how many call minutes you have spent. Free, for Android 12 or newer. The app is in Spanish.

It covers mobile and Wi-Fi data per app, separate plans for your SIM and eSIM, a daily budget, alerts before you reach your limit, a usage bar in your notifications, call minutes per contact, and history by day and hour. International and toll-free numbers follow Ecuador's rules (+593).

**Install:** download `ManagerData.apk` from the [latest version](https://github.com/FerchoLabs-apps/managerdata/releases/latest) and open it. If Play Protect warns you, tap **More details**, then **Install anyway**. Then turn on **Usage access** for Manager Data. The app has no internet permission.

---

[☕ Invítame un café · Buy me a coffee](https://ko-fi.com/slidertool) · fercholabs@outlook.com
