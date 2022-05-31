Para crear un Job nuevo al DarkRP tienes que utilizar el siguiente código:
# 1. Job

    TEAM_TRABAJO = DarkRP.createJob("Trabajo", {
        color = Color(80, 5, 255, 0),
        model = "models/player/swat.mdl",
        description = [[Descripción.]],
        weapons = {"med_kit"},
        command = "trabajo",
        max = 5,
        salary = 200,
        vote = true,
        hasLicense = true,
    })

# 2. Nombre
La primera línea declara un nuevo Job llamado **Trabajo**, contiene la siguiente información:

    TEAM_TRABAJO = DarkRP.createJob("Trabajo", {

La parte que dice **TEAM_TRABAJO** es el nombre código del Job, esto lo utilizan varios addons de paga para añadir una whitelist o blacklist de que Jobs son necesarios para X addon.
La otra parte que dice **Trabajo** es el nombre que todos los jugadores verán en el F4 o en otros menus para el DarkRP.

**Nota**: Recuerda siempre tener distintos **TEAM_** si escribes todos los Jobs con el mismo código, puede ocasionar problemas a largo plazo. Si tienes dudas para ver que escribir en el Job de nombre codigo, aquí están unos ejemplos:

    TEAM_CIVIL
    TEAM_CIUDADANO
    TEAM_PERSONA
    TEAM_ARMERO
    TEAM_GUNDEALER
    TEAM_VENDEDORARMAS
    TEAM_POLICIA
    TEAM_COP
    TEAM_OFICIAL
    TEAM_CRIMINAL
    TEAM_ILEGAL
    TEAM_DELINCUENTE

# 3. Color
La línea **color** define de que color será y se mostrara a los jugadores el Job, se declara la siguiente información:

    color = Color(80, 5, 255, 0)

Los colores pueden ser generados [Aqui](https://www.w3schools.com/colors/colors_rgb.asp) mediante colores Rojo Verde Azul, esto resaltara el job con un color distinto al de los demás, por ejemplo puedes poner que los civiles sean de color verde y los criminales de color naranjo.

# 4. Modelo
La línea **model** declara que modelo usara el Job, es fácil sacar el modelo del Job que quieres usar, si estas dentro del Garry's Mod, ve al menú de selección de Playermodels, presiona segundo clic en el modelo y selecciona la opción **Copiar al portapapeles**.
De esta manera podrás copiar el modelo que quieres para tu Job. La siguiente información se declara de esta forma

    model = "models/player/swat.mdl"

Si quieres poner múltiples Playermodels, tienes que hacer lo siguiente.
Debes usar los símbolos **{}** para crear una tabla con los Playermodels que deseas usar, los siguientes métodos sirven, usa el que mas te acomode:

Primer método:

    model = { "models/player/swat.mdl", "models/player/fbi.mdl", "models/player/apg.mdl" }


Segundo método:

    model = {
       "models/player/swat.mdl",
       "models/player/fbi.mdl",
       "models/player/apg.mdl"
    }

**Nota**: Al terminar de escribir tu tabla, debes colocar una coma después de cada Playermodels hasta el penúltimo modelo, tal como se muestra en los ejemplos.

# 5. Descripción
Como su nombre lo dice, la descripción es la descripción que tiene el Job, puedes utilizar esto para explicar brevemente que hace el Job o que función cumple, eso es útil para nuevos usuarios de ver fácilmente de que consta el Job a detalles.
Existen 2 formas de colocar descripciones, utiliza la que mas te acomode:

Primer método:

    description = [[Con estos símbolos puedes poner una larga descripción
    También puedes poner saltos de líneas con solo presionar enter
    De esta forma puedes poner una buena descripción del job]]

    Como se vera:
    Con estos símbolos puedes poner una larga descripción
    También puedes poner saltos de líneas con solo presionar enter
    De esta forma puedes poner una buena descripción del job

Segundo método:

    description = "Las comillas cumplen la misma función que los [[]] pero son mas limitados\nAparte, para hacer salto de línea debes poner el símbolo\n para el salto de línea"

    Como se vera:
    Las comillas cumplen la misma función que los [[]] pero son mas limitados
    Aparte, para hacer salto de línea debes poner el símbolo
     para el salto de línea

# 6. Armas

La línea **weapons** declara que armas tendrá el Job, cuando te cambies de Job a uno que contenga armas, siempre reaparecerás con las armas de ese Job, aquí un ejemplo de como añadir armas:

El Job solo tendrá el medikit:

    weapons = {"med_kit"}

El Job aparecerá con el medikit y una pistola para defenderse:

    weapons = {"med_kit", "weapon_pistol"}

U otro método para añadir armas:

    weapons = {
        "med_kit",
        "weapon_pistol"
    }

**Nota**: Las armas deben ir entre comillas, por ejemplo: "weapon_shotgun"
**Nota**: Recuerda las comas, también que la ultima arma no lleva coma.
**Nota**: Esto tampoco reemplaza las armas que una persona aparece por defecto, aquí el [codigo](https://github.com/FPtje/darkrpmodification/blob/master/lua/darkrp_config/settings.lua#L364).
**Nota**: Esto no hará aparecer munición para el Job.

# 7. Comando
La línea **command** es esencial para que funcione el Job, sino el addon DarkRP te mostrara un error diciendo que este Job no esta disponible para nadie.
Su función es la de añadir un comando para usar con el Job, por ejemplo:

    command = "trabajo"

    Dentro del juego:
    /trabajo

De esta forma es posible usar el Job **Trabajo** utilizando el comando **/trabajo**

# 8. Máximo
Para restringir un limite de personas que pueden utilizar este Job, se utiliza la línea **max**, para restringir un máximo de 5 personas se escribe el siguiente código.

    max = 5

Para eliminar el limite de Jobs se escribe el siguiente código:

    max = 0

# 9. Sueldo/Salario
La línea **salary** establece cuanto dinero gana el Job cada cierta cantidad de segundos, la configuración del tiempo de paga se puede encontrar [aquí](https://github.com/FPtje/darkrpmodification/blob/master/lua/darkrp_config/settings.lua#L246).
Puedes establecer una cantidad fija de sueldo escribiendo el siguiente código:

    salary = 150

Si deseas utilizar el sueldo por defecto del DarkRP, debes utilizar el siguiente código ([GM.Config.normalsalary](https://github.com/FPtje/darkrpmodification/blob/master/lua/darkrp_config/settings.lua#L242)):

    salary = GM.Config.normalsalary

También puedes multiplicar el sueldo por defecto utilizando el siguiente código:

    salary = GM.Config.normalsalary * Numero

    salary = GM.Config.normalsalary * 3
    salary = GM.Config.normalsalary * 1.5
    salary = GM.Config.normalsalary * 0.7

**Nota**: Para multiplicar el sueldo, **NO** utilices comas.

# 10. Votación
La línea **vote** establece si el Job requiere de una votación publica para que alguien pueda obtener el Job, esto puede resultar útil para Jobs como el Alcalde o un Líder Policial, para establecer que el Job requiere de una votación, debes escribir el siguiente código.

    vote = true

Si deseas que no necesite una votación, debes escribir el siguiente código:

    vote = false

# 11. Licencia
La línea **hasLicense** establece si el Job aparece con un permiso de armas, esto generalmente sirve para que los Jobs que venden armas no reciban problemas dentro del nivel Roleplay para vender sus armas, aunque esto se utiliza generalmente solamente para los Jobs policiales.
Para definir que el Job tenga una licencia, debes escribir:

    hasLicense = true

Si deseas que no necesite una licencia, escribe:

    hasLicense = false

# 12. Conclusión
Si has escrito un código así:

    TEAM_TRABAJO = DarkRP.createJob("Trabajo", {
        color = Color(80, 5, 255, 0),
        model = "models/player/swat.mdl",
        description = [[Descripción.]],
        weapons = {"med_kit"},
        command = "trabajo",
        max = 5,
        salary = 200,
        vote = true,
        hasLicense = true,
    })

Enhorabuena has logrado crear tu primer Job.

***
# 13. Problemas
##  13.1 He escrito bien mi código ¿Por que aparece con problemas?
R: Si tienes un código de este estilo:

    TEAM_POLICIA = DarkRP.createJob("Policia", {
        color = Color(80, 80, 255, 0)
        model = "models/player/swat.mdl"
        description = [[Descripción.]]
        weapons = {"weapon_m4a1", "weapon_pistol"}
        command = "policia"
        max = 5
        salary = 700
        vote = true
        hasLicense = true
    })

A simple vista se puede notar un error de principiante, has olvidado colocar todas las comas al final de cada línea de código. Para arreglar esto, solo necesitas poner las comas al final de cada línea y te debería quedar algo así:

    TEAM_POLICIA = DarkRP.createJob("Policia", {
        color = Color(80, 80, 255, 0),
        model = "models/player/swat.mdl",
        description = [[Descripción.]],
        weapons = {"weapon_m4a1", "weapon_pistol"},
        command = "policia",
        max = 5,
        salary = 700,
        vote = true,
        hasLicense = true,
    })

## 13.2 No me aparecen las armas ¿Por que?
Si tienes una línea de código de esta forma:

    weapons = {weapon_punch, medikit}

Has olvidado poner el nombre de las armas entre comillas, esto se arregla fácil y el código debería quedar de esta forma:

    weapons = {"weapon_punch", "medikit"}

Los siguientes ejemplos son formas **INCORRECTAS** de poner armas:

    weapons = {weapon_punch}                 -- No tiene comillas, solución: {"weapon_punch"}
    weapons = "weapon_ak47"                  -- No es una tabla, solución: {"weapon_ak47"}
    weapons = {"weapon_m4a1, weapon_pistol"} -- Colocaste que toda la tabla es un arma, solución: {"weapon_m4a1", "weapon_pistol"}
    weapons = {"weapon_rpg" "medikit"}       -- Olvidaste separar las armas con comas, solución: {"weapon_rpg", "medikit"}

## 13.3 Los modelos no me aparecen ¿Por que?
Estas son las formas **CORRECTAS** de poner modelos:

    model = "models/player/swat.mdl"

    model = {"models/player/freeman.mdl"} -- Los {} son innecesarios pero es una forma de colocarlos

    model = {
        "models/player/police01.mdl",
        "models/player/police02.mdl",
        "models/player/police03.mdl",
        "models/player/police04.mdl",
        "models/player/police05.mdl",
        "models/player/police06.mdl",
        "models/player/police07.mdl"
    }

Estas son las formas **INCORRECTAS** de poner modelos:

    model = models/player/alyx.mdl                               -- No esta entre comillas ("")
    model = "models/player/gman.mdl", "models/player/breen.mdl"  -- No es una tabla
    model = {
        "models/player/gman.mdl,
        models/player/civil_protection.mdl,
        models/player/police.mdl"
    }                                                            -- Toda la tabla es un modelo, la versión correcta estara abajo

    model = {
        "models/player/gman.mdl",
        "models/player/civil_protection.mdl",
        "models/player/police.mdl"
    }   