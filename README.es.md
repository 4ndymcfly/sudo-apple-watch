<div align="center">

[English](README.md) · **Español**

<img src="assets/logo.svg" width="112" alt="Logo: un reloj con un prompt de terminal y una marca de aprobación">

# sudo con tu Apple Watch

**Aprueba `sudo` desde la muñeca, en un Mac sin sensor Touch ID.**<br>
Guía paso a paso: revisa el módulo, instálalo a mano y sabe cómo deshacerlo.

![Guía](https://img.shields.io/badge/gu%C3%ADa-paso%20a%20paso-0e7490) ![Probado](https://img.shields.io/badge/probado-macOS%2027%20%C2%B7%20Mac%20mini%20M4-14121f) ![Licencia](https://img.shields.io/badge/licencia-MIT-15803d)

<img src="https://github.com/mostpinkest/pam-watchid/blob/docs/demo.gif?raw=true" width="640" alt="Demo del autor de pam-watchid: sudo aprobado con un Apple Watch">

<sub>Demo del autor de <a href="https://github.com/mostpinkest/pam-watchid">pam-watchid</a>.</sub>

</div>

> [!IMPORTANT]
> **El módulo que hace que esto funcione no lo he escrito yo.** Es [**mostpinkest/pam-watchid**](https://github.com/mostpinkest/pam-watchid), y lo uso sin modificar. Este repositorio no contiene código del módulo: es mi guía — cómo lo revisé, cómo lo instalé a mano y cómo deshacerlo. Si te sirve, dale la estrella al [proyecto original](https://github.com/mostpinkest/pam-watchid).

## Qué es esto — y qué no es

- **Es** una alternativa manual y auditable al instalador rápido del proyecto: cada cambio es un comando que puedes leer antes de ejecutarlo.
- **Está** fijada al commit exacto del proyecto original que revisé, así que lo que compilas es lo que describe esta guía.
- **No es** un fork, ni un envoltorio, ni un módulo PAM nuevo. Nada de aquí sustituye ni parchea `pam-watchid`.
- **No es** una promesa de compatibilidad: abajo está exactamente lo que probé, y todo lo demás sigue las [instrucciones originales](https://github.com/mostpinkest/pam-watchid#installation).

## Créditos

| Proyecto | Aportación |
|---|---|
| [Reflejo/pam-touchID](https://github.com/Reflejo/pam-touchID) (2016) | el módulo original, para Touch ID |
| [biscuitehh/pam-watchid](https://github.com/biscuitehh/pam-watchid) (2019) | el fork que añadió el Apple Watch |
| [mostpinkest/pam-watchid](https://github.com/mostpinkest/pam-watchid) | el fork mantenido que usa esta guía |

Gracias también a [todas las personas que han aportado código](https://github.com/mostpinkest/pam-watchid/graphs/contributors). El módulo se publica con la licencia Unlicense; esta guía es MIT (ver [Licencia](#licencia)).

## Por qué

macOS puede aprobar `sudo` con Touch ID mediante `pam_tid.so`. Con un Mac mini y un teclado de otra marca no hay sensor, así que me tocaba escribir la contraseña cada vez. `pam-watchid` le pide a macOS «biometría **o dispositivo asociado**», y el reloj cuenta.

## Requisitos

- Un Apple Watch autorizado a desbloquear las apps y tu Mac, en Ajustes del Sistema.
- Xcode o las Command Line Tools de Xcode, actualizados para tu versión de macOS (es el requisito del proyecto original; aportan `swiftc`, `make` y `git`). Para instalar las Command Line Tools: `xcode-select --install`
- **Probado por mí:** Mac mini M4 (Apple Silicon), macOS 27, commit `ce04b062ccb70ac781a68c832f9d84bb42816718` del módulo. El comando de compilación de abajo es para Apple Silicon; en Intel, sigue las [instrucciones originales](https://github.com/mostpinkest/pam-watchid#installation).

## Seguridad ante todo

> [!CAUTION]
> Vas a cambiar cómo se autentica `sudo`. Deja abierto un segundo terminal con `sudo -s` hasta que lo hayas probado todo: si algo sale mal, podrás deshacerlo desde ahí. No lo cierres antes de tiempo.

Entiende en qué estás confiando antes de instalar:

- **Es un módulo PAM de terceros en la ruta de autenticación de `sudo`.** Un éxito `sufficient` aprueba `sudo` sin tu contraseña, así que el código del módulo importa tanto como el propio `sudo`. Por eso esta guía compila desde el código fuente, fijado a un commit revisado, en lugar de pasar un instalador remoto por un shell.
- **Lo que encontré al revisar ese commit:** un solo archivo Swift de unas 100 líneas (`Sources/pam-watchid/pam_watchid.swift`). Sin red, sin escribir archivos, sin abrir otros programas. Si no se puede usar el reloj, o la evaluación falla, devuelve `PAM_IGNORE` y `sudo` pasa a la contraseña; también se aparta ante `sudo -A` / `--askpass`. Vuelve a leerlo tú: la revisión es el objetivo.
- **La aprobación es una acción física en el reloj:** te pide pulsar dos veces el botón lateral. Tenlo en cuenta con un reloj desbloqueado cerca de tu Mac.
- **El módulo instalado pertenece a root y es de solo lectura** (`root:wheel`, modo `444`), así que tu usuario normal no puede sustituirlo en silencio.
- **El alcance es solo `sudo`:** ni el inicio de sesión, ni `su`, ni la pantalla bloqueada, ni SSH.

## Instalación

El proyecto tiene un instalador rápido. Yo prefiero hacerlo a mano, para ver cada cambio.

**1. Descarga la versión exacta que revisé**

```sh
git clone https://github.com/mostpinkest/pam-watchid.git
cd pam-watchid
git checkout ce04b062ccb70ac781a68c832f9d84bb42816718
```

**2. Léelo.** Un solo archivo: `Sources/pam-watchid/pam_watchid.swift`. Contrástalo con las notas de [Seguridad ante todo](#seguridad-ante-todo) antes de compilar nada.

**3. Compílalo, sin `sudo`**

```sh
swiftc Sources/pam-watchid/pam_watchid.swift -o pam_watchid.so \
  -target arm64-apple-macosx10.15 -emit-library
```

**4. Haz una copia de tu configuración actual**, si la tienes

```sh
[ -f /etc/pam.d/sudo_local ] && cp /etc/pam.d/sudo_local ~/sudo_local.backup
cat /etc/pam.d/sudo_local 2>/dev/null
```

Mira lo que ya hay. No borres otras líneas `auth`, y si ya existe una línea `pam_watchid.so`, no añadas una segunda. El proyecto original indica que el orden de las líneas es el orden de ejecución, y que si no estás seguro de dónde va la línea, va la primera.

**5. Instala el módulo**

```sh
sudo mkdir -p /usr/local/lib/pam
sudo install -o root -g wheel -m 444 pam_watchid.so /usr/local/lib/pam/pam_watchid.so.2
```

**6. Actívalo**

```sh
echo 'auth       sufficient     pam_watchid.so' | sudo tee -a /etc/pam.d/sudo_local
cat /etc/pam.d/sudo_local
```

Confirma que el archivo contiene exactamente lo que esperas antes de probar: una sola línea `pam_watchid.so` y tus líneas anteriores intactas.

**7. Pruébalo** (con ese segundo terminal root aún abierto)

```sh
sudo -k && sudo -v
```

El reloj te pide que pulses dos veces el botón lateral. Cierra el terminal de seguridad solo cuando esto funcione — y cuando también hayas visto funcionar la contraseña de reserva con el reloj fuera de alcance.

## Conviene saber

- `sudo_local` es el archivo que Apple ofrece para esto, y se conserva al actualizar el sistema.
- Si el reloj no está cerca, te pide la contraseña como siempre.
- **tmux y screen**: puede que ahí no aparezca la aprobación. [pam_reattach](https://github.com/fabianishere/pam_reattach) lo resuelve para Touch ID; no lo he probado con el reloj.
- Actualizar el módulo significa repetir esta guía con un commit nuevo — después de revisar qué ha cambiado. No actualices a ciegas: es código de autenticación.

## Deshacerlo

Mantén abierto un terminal root (`sudo -s`) mientras lo deshaces, igual que durante la instalación.

**Opción A — retira solo este cambio** (conserva el resto de ajustes de `sudo_local`):

```sh
sudo nano /etc/pam.d/sudo_local   # borra la línea pam_watchid.so
sudo rm /usr/local/lib/pam/pam_watchid.so.2
```

**Opción B — restaura tu copia**, solo si la hiciste en el paso 4 y no has cambiado `sudo_local` desde entonces:

```sh
sudo cp ~/sudo_local.backup /etc/pam.d/sudo_local
sudo rm /usr/local/lib/pam/pam_watchid.so.2
```

Después verifica que vuelves a la contraseña:

```sh
sudo -k && sudo -v
```

## Dónde lo uso

[macupdate](https://github.com/4ndymcfly/macupdate/blob/main/README.es.md), mi panel de terminal para tener el Mac al día, se apoya en esto para aprobar las actualizaciones desde el reloj.

## Licencia

Esta guía tiene [licencia MIT](LICENSE). No contiene código de `pam-watchid`, que tiene [su propia licencia](https://github.com/mostpinkest/pam-watchid/blob/main/LICENSE) (Unlicense).
