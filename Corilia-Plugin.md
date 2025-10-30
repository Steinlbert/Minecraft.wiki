#  Plugin Corilia

Corilia is a Spigot Plugin that includes many features in one Plugin.
I list some of them:
*Protectet Citys
*Combatlog
*Private Türen kisten und trapdors
*Anpassbare Eroberungen

versions:
1.21.1 --Spigot
1.21.8 (possibly later versions also should work, but not testet) --Spigot

https://github.com/Steinlbert/Minecraft/tree/main/selfmade

## Commands zu Stadterstellung (needed permission Admin)
  **corilia-new-city**  usage: /<command> <city> - description: Erstellt eine neue Stadt

  **corilia-config**   usage: /<command> - description: Zeigt die Konfiguration der Städte

  **corilia-add-player**   usage:   /<command> <city> <player> - description: Fügt einen Bewohner zu einer Stadt hinzu

  **corilia-radius**   usage: /<command> <city> <radius> - description: Setzt den Schutzradius einer Stadt

  **corilia-remove-player**  usage: /<command> <city> <player> -  description: Entfernt einen Spieler aus einer Stadt

  **corilia-remove-city**  usage: /<command> <city> -  description: Entfernt eine Stadt

## Commands für Homes (all can use)
  **home**  usage: /<command> [home] - description: Teleportiert zu einem Home

  **set-home**  usage: /<command> <home> - description: Setzt ein Home

  **remove-home**  usage: /<command> <home>-  description: Entfernt ein Home

  **list-homes**  usage: /<command> - description: Listet alle Homes

  **back**  usage: /<command> -  description: Teleportiert zurück zur letzten Position
 
## Commands für Private Chests (all can use)
 **private** usage: /<command> remove <player/all> | /<command> add <player> |

## Commands für Eroberungen (needed permission Admin)
  **conquest**  usage: /<command> <city> <on|off> | /<command> add-attacker <player> | /<command> add-defender <player> | /<command> remove-attacker <player> | /<command> remove-defender <player> | /<command> list-teams -description: Verwaltet Eroberungen


## Bilder

Chest locked from a other player.

<img width="709" height="482" alt="grafik" src="https://github.com/user-attachments/assets/e5a2f46a-a7aa-49cc-8cdc-8b659b6409df" />

Chest locked where you the Player add another Player

<img width="710" height="437" alt="grafik" src="https://github.com/user-attachments/assets/e767ea95-4302-4182-b580-170c28129b2d" />

Trying to build or break Blocks in a City where you not a member

<img width="696" height="342" alt="grafik" src="https://github.com/user-attachments/assets/a73a8110-65c4-4bc6-b6fb-20d3e0a9bcfc" />

Starting a Conquest

<img width="803" height="148" alt="grafik" src="https://github.com/user-attachments/assets/16298fbd-8a0f-4773-b2ab-60aa191de423" />

Adding a Player for Preparation Conquest (add-attacker / add-defender)

<img width="885" height="266" alt="grafik" src="https://github.com/user-attachments/assets/fa2d5901-583b-4713-9309-f85b1140d90f" />

After a Death in a conquest (no one can join except Admin as spectator)

<img width="674" height="195" alt="grafik" src="https://github.com/user-attachments/assets/b04107ec-a070-4917-bffd-4c5aa552c708" />

Scorebord for Conquest (200 blocks = all portection disabeld! - <you can modify in config>)

<img width="280" height="150" alt="grafik" src="https://github.com/user-attachments/assets/d9804c3b-92c2-4928-b45f-eca083bf055e" />

Config data

<img width="641" height="163" alt="grafik" src="https://github.com/user-attachments/assets/38214c71-fd64-4be7-bfdc-007f4cad3f5c" />

server reload

<img width="764" height="100" alt="grafik" src="https://github.com/user-attachments/assets/8a56cee4-7696-4520-8b69-bc24e8aed04b" />

## Exampel configs:

### chests.yml

settings:
  Enabled: 'on'
  Shulker?: -off
  players:
    Steinlbert: all
    Steinlbert_remove: all
    Steinlbert_add: '0'
chests:
  world,-34,67,-39:
    Steinlbert: owner
  world,-33,67,-36:
    Fred: owner
  world,-18,71,-44:
    Fred: owner
  Fred: '0'
  world,-22,64,-52:
    Fred: owner
  world,-20,64,-52:
    Fred: owner
  world,-20,63,-52:
    Steinlbert: owner
    TestSteinlbert: access
  world,-77,66,-16:
    TestSteinlbert: access
  world,-81,66,-14:
    Fred: owner
  world,-81,66,-12:
    Steinlbert: owner
  world,-84,66,-14:
    Steinlbert: owner
  world,-85,66,-14:
    Steinlbert: owner
players: {}

### city.yml

Test-stadt:
  LocX: -22
  LocY: 81
  LocZ: -97
  Spieler: {}
  radius: 50

### combat.yml

combatlog: ''
enabled: 'true'
time-seconds: 40

### conquest.yml

conquest:
  settings:
    conquest-set: 'off'
    boarder-size: 777
    boarder-shrinking-rate: 50
    death-spectator: 'off'
    protection-shrinking-time: 11
    protection-shrinking-amount: 10
    conquest-radius: 0
    conquest-in-progress: false
    active-cities:
      city1:
        name: Test-stadt
        centerX: -22
        centerZ: -97
        world: world
conquest-attacker:
  Steinlbert: Steinlbert
conquest-defender:
  SteinlbertTest: SteinlbertTest

### homes.yml

Homes:
  settings:
    allowed homes: 3
  Steinlbert:
    Kisten-test:
      x: -84.39430020154064
      y: 68.0
      z: -6.21283767255682
      world: world

## Bug Report

Feel free to report Bugs some testing is still needed to finish this job..

Bugs report klick on the Tab <Issues>.

<img width="887" height="178" alt="grafik" src="https://github.com/user-attachments/assets/12b11093-ad96-474a-b0b1-e9d322c9e643" />



Please share you Logs from the server otherwise debuging is really nearly impossible \minecraft\testserver\logs
Exampel-log:

[latest.log](https://github.com/user-attachments/files/23239972/latest.log)


