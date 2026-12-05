# Worldwide Weather Watcher (STM32 Nucleo-L476RG)

Station météo embarquée écrite en **C** (STM32 HAL) pour la carte **NUCLEO-L476RG** (ARM Cortex-M4, 80 MHz).
Elle mesure la température, l'humidité et la luminosité, horodate chaque mesure grâce à la RTC, puis enregistre les données sur **carte SD** et les affiche sur une **console série**.

> Version du firmware : `1.2.0`

## Fonctionnalités

- **Mesures** : température et humidité (DHT11), luminosité en lux (BH1750).
- **Horodatage** par la RTC interne (quartz LSE 32,768 kHz, avec repli automatique sur l'oscillateur LSI si le quartz ne démarre pas).
- **Journalisation sur carte SD** (FatFs, SPI) au format CSV : fichiers `AAMMJJ_0.LOG`, archivés en `AAMMJJ_N.LOG` quand `FILE_MAX_SIZE` est atteint.
- **4 modes de fonctionnement** pilotés par deux boutons et une LED RGB (voir plus bas).
- **Console de configuration** via UART (ST-LINK) : intervalle de mesure, seuils, date et heure, etc.
- **Paramètres sauvegardés en Flash** (émulation d'EEPROM sur la dernière page, protégée par un mot magique et un CRC).
- **Acquisition non bloquante** : les boutons et la console restent réactifs pendant les mesures, avec un `TIMEOUT` par capteur.
- **Contrôles de cohérence** : alerte si la température sort de la plage `[MIN_TEMP_AIR ; MAX_TEMP_AIR]`, si l'humidité dépasse 100 %, ou si un capteur ne répond pas.
- **Module GPS** (NMEA `$GPRMC` / `$GNRMC`, USART3) implémenté, désactivé par défaut (`WWW_ENABLE_GPS 0`).

## Matériel

| Composant | Rôle | Interface | Broches |
|-----------|------|-----------|---------|
| NUCLEO-L476RG | Microcontrôleur | n/a | n/a |
| DHT11 | Température + humidité | 1 fil (GPIO open-drain) | PB0 |
| BH1750 | Luminosité (lux) | I2C1, adresse `0x23` | PB8 (SCL), PB9 (SDA) |
| Module carte SD | Journalisation | SPI1 + CS | PA5 (SCK), PA6 (MISO), PA7 (MOSI), PB6 (CS) |
| LED RGB (anode commune) | Indication du mode / des erreurs | GPIO | PA0 (R), PA1 (G), PA4 (B) |
| Bouton rouge | Maintenance / configuration | GPIO + EXTI | PC13 (bouton B1 de la carte) |
| Bouton vert | Mode économique | GPIO | PC0 (A5) |
| Module GPS (optionnel) | Position | USART3, 9600 bauds | PC10 (TX), PC11 (RX) |
| Console série | Affichage et commandes | USART2, 115200 8N1 | PA2 / PA3 (port COM ST-LINK) |

## Modes de fonctionnement

| Mode | LED | Comportement | Accès |
|------|-----|--------------|-------|
| **Standard** | Verte | Mesure toutes les `LOG_INTERVAL` (10 min par défaut) et écrit sur la SD | Mode par défaut |
| **Configuration** | Jaune | Acquisition arrêtée, commandes disponibles par UART, retour automatique en standard après 30 min d'inactivité | Démarrer la carte avec le bouton rouge enfoncé |
| **Économique** | Bleue | Intervalle de mesure doublé | Bouton vert maintenu 5 s depuis le mode standard |
| **Maintenance** | Orange | Mesures affichées en direct toutes les 5 s, carte SD démontée (retrait sans risque) | Bouton rouge maintenu 5 s |

Les erreurs (capteur muet, carte SD absente ou pleine, RTC en défaut) sont signalées par des clignotements de la LED RGB et des messages sur la console.

## Commandes du mode configuration

À taper dans un terminal série (115200 bauds, 8N1), sous la forme `NOM=VALEUR` :

| Commande | Rôle |
|----------|------|
| `LOG_INTERVAL=10` | Intervalle de mesure en minutes (1 à 1440) |
| `LOG_INTERVAL_S=10` | Intervalle en secondes (5 minimum, pour les tests) |
| `TIMEOUT=30` | Délai avant abandon d'une mesure (s) |
| `FILE_MAX_SIZE=2048` | Taille maximale d'un fichier `.LOG` avant archivage (octets) |
| `LUMIN=1` `LUMIN_LOW=500` `LUMIN_HIGH=10000` | Activation du capteur et seuils de luminosité (lux) |
| `TEMP_AIR=1` `MIN_TEMP_AIR=-10` `MAX_TEMP_AIR=60` | Activation et plage de température valide (°C) |
| `HYGR=1` `HYGR_MINT=0` `HYGR_MAXT=50` | Activation et plage de température dans laquelle l'humidité est prise en compte |
| `CLOCK=HH:MM:SS` `DATE=MM,JJ,AAAA` `DAY=MON..SUN` | Réglage de la RTC |
| `SHOW` `VERSION` `RESET` `HELP` `EXIT` | Affichage des paramètres, version, valeurs par défaut, aide, sortie |

## Format des données

Chaque mesure est une ligne CSV (séparateur `;`), affichée sur la console et écrite dans le fichier du jour :

```
DATE_HEURE;MODE;TEMP_AIR_C;HYGR_PCT;LUMIN_LUX;LUMIN_NIVEAU
```

Le niveau de luminosité vaut `FAIBLE`, `MOYENNE` ou `FORTE` selon les seuils `LUMIN_LOW` et `LUMIN_HIGH`.
Avec le GPS activé, deux colonnes `LATITUDE;LONGITUDE` sont ajoutées après `MODE`.

## Structure du projet

```
smt32AI/
├── Core/
│   ├── Inc/              # en-têtes (config, pilotes, modules)
│   └── Src/
│       ├── main.c        # initialisation horloge, périphériques, boucle principale
│       ├── www_app.c     # logique applicative : modes, acquisition, commandes
│       ├── dht11.c       # pilote DHT11 (protocole 1 fil, temporisation par DWT)
│       ├── bh1750.c      # pilote BH1750 (I2C)
│       ├── sd_spi.c      # pilote carte SD en SPI
│       ├── sdlog.c       # journal des mesures (FatFs, archivage)
│       ├── rtc_clock.c   # lecture et réglage de la RTC
│       ├── settings.c    # paramètres en Flash (CRC)
│       ├── console.c     # console UART (réception par interruption)
│       ├── buttons.c     # anti-rebond et appui long
│       ├── rgb_led.c     # LED RGB (PWM logiciel via SysTick)
│       └── gps.c         # décodage des trames NMEA
├── Drivers/              # HAL STM32L4 et CMSIS
├── Middlewares/          # FatFs
├── cmake/                # toolchain arm-none-eabi-gcc
└── smt32AI.ioc           # configuration STM32CubeMX
```

Réglages à la compilation (brochage, `WWW_ENABLE_SD`, `WWW_ENABLE_GPS`, `WWW_FAST_TEST`) : `smt32AI/Core/Inc/www_config.h`.

## Compilation et flash

Prérequis : [arm-none-eabi-gcc](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads), CMake ≥ 3.22 et Ninja.

```bash
git clone https://github.com/islamyt91-lang/stm32-meteo-station.git
cd stm32-meteo-station/smt32AI

cmake --preset Debug
cmake --build build/Debug
```

Flash de la carte (Nucleo branchée en USB), par exemple avec STM32CubeProgrammer ou OpenOCD :

```bash
openocd -f interface/stlink.cfg -f target/stm32l4x.cfg \
        -c "program build/Debug/smt32AI.elf verify reset exit"
```

Ouvrir ensuite un terminal série sur le port COM de la ST-LINK à **115200 bauds, 8N1**.

> Astuce pour les démos : compiler avec `-DWWW_FAST_TEST=1` pour avoir un intervalle de 10 s au lieu de 10 min.

## Technologies

- Langage **C11**, bibliothèque **STM32 HAL** (STM32L4xx)
- **CMake** + **Ninja**, toolchain `arm-none-eabi-gcc`
- **FatFs** (système de fichiers FAT sur carte SD)
- Protocoles : I2C, SPI, UART, protocole 1 fil (DHT11), NMEA (GPS)
- Configuration des périphériques avec **STM32CubeMX**

## Améliorations prévues

- [ ] Activer et valider le module GPS (code déjà écrit)
- [ ] Ajouter un capteur de pression
- [ ] Exploiter les fichiers `.LOG` (courbes, statistiques)

## Auteur

**Islam Abdelhadi**, étudiant en informatique (2e année), Alger.
GitHub : [@islamyt91-lang](https://github.com/islamyt91-lang)
