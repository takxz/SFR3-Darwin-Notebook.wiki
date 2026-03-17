------------------------------------------------------------------------------------------------------------------------------------
| Événement (URL/Route) | Méthode (Sens) | Paramètres (Params)                               | Rendu Espéré / Effet                                                                        |
------------------------------------------------------------------------------------------------------------------------------------
| connection            | Système (In)   | N/A                                               | Ajoute le joueur à Redis. Émet `playerCount` à tous.                                        |
| disconnect            | Système (In)   | N/A                                               | Retire le joueur. Émet `playerDisconnected` à l'adversaire et `playerCount` à tous.          |
------------------------------------------------------------------------------------------------------------------------------------
| findMatch             | Client -> Srv  | Aucun                                             | Recherche un match. Émet `matchFound` (si trouvé) ou `waitingForMatch` (en attente).         |
| playerReady           | Client -> Srv  | Aucun                                             | Marque le joueur comme prêt. Émet `battleStart` une fois que les deux joueurs sont prêts.    |
| playerAction          | Client -> Srv  | { action: 'ATTACK' | 'DEFEND' | 'HEAL' }           | Calcule l'action. Émet `gameUpdate` avec les nouveaux PV, le tour suivant et les logs.      |
| getPlayerCount        | Client -> Srv  | Aucun                                             | Demande le nombre de joueurs. Émet `playerCount` uniquement au demandeur.                   |
------------------------------------------------------------------------------------------------------------------------------------
| matchFound            | Srv -> Client  | { roomId: string, players: object }               | Informe les deux joueurs qu'un adversaire a été trouvé et envoie l'état initial du combat.   |
| waitingForMatch       | Srv -> Client  | Aucun                                             | Informe le joueur qu'il est seul en file d'attente.                                         |
| battleStart           | Srv -> Client  | { turn: string }                                  | Démarre officiellement le combat et indique qui commence.                                   |
| gameUpdate            | Srv -> Client  | { players, turn, lastLog, result }                | Mise à jour après chaque action : HP, tour, message de log et résultat final si jeu fini.    |
| playerDisconnected    | Srv -> Client  | Aucun                                             | Informe l'adversaire que le combat est abandonné par déconnexion.                            |
| playerCount           | Srv -> Client  | number                                            | Met à jour le compteur de joueurs connectés sur l'interface.                                |
| error                 | Srv -> Client  | message: string                                   | Message d'erreur (ex: "Pas votre tour !").                                                   |
------------------------------------------------------------------------------------------------------------------------------------

Structure de l'État de Combat (Battle State) :
{
    roomId: "battle_idA_idB",
    players: {
        "socket_id": {
            hp: 100,
            maxHp: 100,
            inventory: { potion: 3 },
            action: 'IDLE' | 'ATTACK' | 'HIT' | 'HEAL' | 'DEATH'
        }
    },
    turn: "socket_id_du_joueur_actif",
    logs: ["Message 1", "Message 2", ...]
}

Détails des Actions :
- ATTACK : Inflige entre 10 et 20 de dégâts à l'adversaire.
- DEFEND : (Action à implémenter pour réduire les dégâts, actuellement simple log).
- HEAL   : Consomme une potion (si > 0) et soigne 30 PV.
- Action : 'HIT' et 'DEATH' sont des états visuels envoyés pour l'animation côté client.


