# Télécommande

Application Android qui remplace, par le Wi-Fi, la télécommande d'un décodeur TV Orange UHD et d'une TV LG webOS.

**[Télécharger telecommande.apk](https://github.com/Dugabar/telecommande-apk/raw/main/telecommande.apk)** (version 1.7.1, Android 8 ou plus récent)

## Installer

1. Ouvre le fichier téléchargé sur le téléphone et autorise l'installation depuis cette source.
2. Allume la TV et le décodeur, et connecte le téléphone au même réseau Wi-Fi.
3. Lance l'application : elle cherche les appareils. Accepte ensuite la demande affichée sur la TV LG.

## Allumer la TV depuis le téléphone

Une TV LG éteinte n'écoute le téléphone que si elle y est autorisée. Dans ses réglages, active **TV Mobile activée** (« Mobile TV On »), ainsi que l'allumage par Wi-Fi s'il est proposé. Ouvre ensuite l'application une fois avec la TV allumée, pour qu'elle retienne son adresse.

## Widgets

Dix widgets sont disponibles : télécommande simple ou complète, flèches, pavé numérique, chaînes favorites, programme TV, ambiances et minuterie, applications de la TV LG, lecture et enregistrement, barre fine. Dans l'application, fais un appui long sur un onglet, puis **Ajouter un widget**. Deux boutons, « Tout éteindre » et « Son de la TV », peuvent aussi être ajoutés aux réglages rapides du téléphone.

## Mises à jour

À partir de la version 1.3, l'application cherche elle-même les nouvelles versions ici et les télécharge. Android demande une confirmation la première fois, et à chaque fois avant Android 12.

L'application ne communique qu'avec les appareils du réseau local, avec GitHub pour ses mises à jour et avec [XML TV Fr](https://xmltvfr.fr) pour le programme TV, dont les images viennent des sites qu'il indique. La commande vocale passe par la reconnaissance vocale du téléphone. L'état des appels n'est lu que si tu actives la coupure du son, et rien n'en est envoyé. Elle n'est affiliée ni à Orange ni à LG.

SHA-256 : `cfe622f9958391969a016e2f47c873bfc87f335b54650e41b66e932e087589aa`
