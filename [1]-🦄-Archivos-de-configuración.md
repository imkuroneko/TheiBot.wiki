**El bot estos archivos de configuración:**
- `config.json` la configuración base del bot.
- `twitch.json` la configuración para interactuar con la API de Twitch.
- `channels.json` canales con el que el bot debe interactuar, ya sea para el envío de mensajes de log entrada/salida (privado), mensajes de bienvenida (público), canal de voz presencial (puro decorativo).
- `roles.json` estos son todos los roles que el bot podrá gestionar (ya sean roles únicos, stackeables y el que debe otorgar al usuario cuando se una al servidor).

---

#### config.json
```jsonc
{
    "clientId"  : "", // el ID del bot que utilizarás
    "token"     : "", // el token del bot
    "prefix"    : "", // el prefijo para los comandos de admin
    "guildId"   : "", // el id del servidor donde utilizarás el bot
    "ownerId"   : "", // el id de tu cuenta de discord (para utilizar los comandos de admin)
    "timezoneSv : ""  // la zona horaria donde se encuentre tu servidor; ej: 'America/Asuncion' (para el sistema de cronjobs)
}
```

#### twitch.json
```jsonc
{ // clientId y clientSecret se obtienen desde: https://dev.twitch.tv/console/apps
    "clientId"     : "", // id de tu proyecto
    "clientSecret" : "", // token del proyecto
    "tagAlert"     : "everyone"
}
```

#### channels.json
```jsonc
{
    "presenceVoice"  : "", // canal de voz al que bot se conectará (dejar en blanco si no se utilizará)
    "welcomeChannel" : "", // canal de texto donde enviar los mensajes de bienvenida (dejar en blanco si no se utilizará)
    "log_JoinLeft"   : ""  // canal de texto (privado) donde enviar los mensajes cuando los usuarios entren/salgan del servidor (dejar en blanco si no se utilizará)
}
```

#### roles.json
```jsonc
{
    "roleWhenJoin" : "", // rol por otorgar al usuario al unirse (dejar en blanco si no se utilizará)

    // lista de roles stackeables (puedes tener +1 de cada categoría)
    "stackables" : {
        "alertas" : [
            { "name" : "🎫⠀RaffleAlert", "id" : "665208554726359064" },
            { "name" : "🎥⠀StreamAlert", "id" : "606674875557478416" }
        ],
        "hobbies" : [
            { "name" : "💻⠀Developer", "id" : "461330378691444767" },
            { "name" : "🎨⠀Artist", "id" : "488012857909182464" },
            { "name" : "🎮⠀Gamer", "id" : "467854409284452362" },
            { "name" : "🎥⠀Streamer", "id" : "528826642156748802" }
        ]
    },

    // lista de roles únicos (puedes tener solo 1 de cada categoría)
    "unique" : {
        "colores" : [
            { "name" : "#93b97d", "id" : "908324747098595368" },
            { "name" : "#66c1bc", "id" : "908324738252820520" },
            { "name" : "#ebda79", "id" : "908324743814467595" },
            { "name" : "#7982ef", "id" : "908324749615181824" },
            { "name" : "#ef7993", "id" : "908324733706207303" }
        ]
    }
}
```