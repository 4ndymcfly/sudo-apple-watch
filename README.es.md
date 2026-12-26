<div align="center">

[English](README.md) · **Español**

<img src="assets/logo.svg" width="120" alt="Logo: un reloj con un prompt de terminal">

# sudo con tu Apple Watch

**Guía paso a paso para aprobar `sudo` desde la muñeca, en un Mac sin sensor Touch ID.**

<img src="https://github.com/mostpinkest/pam-watchid/blob/docs/demo.gif?raw=true" width="640" alt="Demo del autor de pam-watchid: sudo aprobado con un Apple Watch">

<sub>Demo del autor de <a href="https://github.com/mostpinkest/pam-watchid">pam-watchid</a>.</sub>

</div>

> [!IMPORTANT]
> **El módulo que hace que esto funcione no lo he escrito yo.** Es [**mostpinkest/pam-watchid**](https://github.com/mostpinkest/pam-watchid), y lo uso sin modificar. Lo que encontrarás aquí es mi guía: cómo lo revisé, cómo lo instalé a mano y cómo deshacerlo. Si te sirve, dale la estrella al [proyecto original](https://github.com/mostpinkest/pam-watchid).

## Créditos

| Proyecto | Aportación |
|---|---|
| [Reflejo/pam-touchID](https://github.com/Reflejo/pam-touchID) (2016) | el módulo original, para Touch ID |
| [biscuitehh/pam-watchid](https://github.com/biscuitehh/pam-watchid) (2019) | el fork que añadió el Apple Watch |
| [mostpinkest/pam-watchid](https://github.com/mostpinkest/pam-watchid) | el fork mantenido que usa esta guía, compatible con macOS 15 o posterior y macOS 27 |

Gracias también a [todas las personas que han aportado código](https://github.com/mostpinkest/pam-watchid/graphs/contributors). El módulo se publica con la licencia Unlicense.

## Por qué

macOS puede aprobar `sudo` con Touch ID mediante `pam_tid.so`. Con un Mac mini y un teclado de otra marca no hay sensor, así que me tocaba escribir la contraseña cada vez. `pam-watchid` le pide a macOS «biometría **o dispositivo asociado**», y el reloj cuenta.

## Antes de empezar

- Un Apple Watch autorizado a desbloquear las apps y tu Mac, en Ajustes del Sistema.
- Las Command Line Tools: `xcode-select --install`
- Probado en un Mac mini M4 con macOS 27 y el commit `ce04b06` del módulo. El comando de compilación de abajo es para Apple Silicon; en Intel, sigue las [instrucciones originales](https://github.com/mostpinkest/pam-watchid#installation).

> [!CAUTION]
> Vas a cambiar cómo se autentica `sudo`. Deja abierto un segundo terminal con `sudo -s` hasta que lo hayas probado: si algo sale mal, podrás deshacerlo desde ahí.

## Instalación

El proyecto tiene un instalador rápido. Yo prefiero hacerlo a mano, para ver cada cambio.

**1. Descarga la versión exacta que revisé**

```sh
git clone https://github.com/mostpinkest/pam-watchid.git
cd pam-watchid
git checkout ce04b06
```

**2. Léelo.** Es un solo archivo de unas 100 líneas, `Sources/pam-watchid/pam_watchid.swift`. Cuando lo revisé: no usa la red, no escribe archivos, no abre otros programas y, si no se puede usar el reloj, `sudo` pasa a la contraseña.

**3. Compílalo, sin `sudo`**

```sh
swiftc Sources/pam-watchid/pam_watchid.swift -o pam_watchid.so \
  -target arm64-apple-macosx10.15 -emit-library
```

**4. Haz una copia de tu configuración actual**, si la tienes

```sh
[ -f /etc/pam.d/sudo_local ] && cp /etc/pam.d/sudo_local ~/sudo_local.backup
```

**5. Instálalo y actívalo**

```sh
sudo mkdir -p /usr/local/lib/pam
sudo install -o root -g wheel -m 444 pam_watchid.so /usr/local/lib/pam/pam_watchid.so.2
echo 'auth       sufficient     pam_watchid.so' | sudo tee -a /etc/pam.d/sudo_local
```

**6. Pruébalo**

```sh
sudo -k && sudo -v
```

El reloj te pide que pulses dos veces el botón lateral.

## Conviene saber

- `sudo_local` es el archivo que Apple ofrece para esto, y se conserva al actualizar el sistema.
- Solo afecta a `sudo`: ni al inicio de sesión, ni a `su`, ni a la pantalla bloqueada, ni a SSH.
- Si el reloj no está cerca, te pide la contraseña como siempre.
- **tmux y screen**: puede que ahí no aparezca la aprobación. [pam_reattach](https://github.com/fabianishere/pam_reattach) lo resuelve para Touch ID; no lo he probado con el reloj.

## Deshacerlo

Borra la línea de `pam_watchid.so` y después el módulo:

```sh
sudo nano /etc/pam.d/sudo_local
sudo rm /usr/local/lib/pam/pam_watchid.so.2
```

## Dónde lo uso

[macupdate](https://github.com/4ndymcfly/macupdate/blob/main/README.es.md), mi panel de terminal para tener el Mac al día, se apoya en esto para aprobar las actualizaciones desde el reloj.

## Licencia

Esta guía tiene [licencia MIT](LICENSE). No contiene código de `pam-watchid`, que tiene [su propia licencia](https://github.com/mostpinkest/pam-watchid/blob/main/LICENSE).
