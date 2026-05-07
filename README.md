#  TP N°6 — Gestion des Processus sous Linux



##  Description

Ce TP porte sur la **gestion des processus sous Linux** : création, surveillance, contrôle des priorités et arrêt de processus depuis le terminal.

---

##  Objectifs

- Maîtriser l'affichage des processus avec `ps` et ses options
- Comprendre les modes de lancement **avant-plan** et **arrière-plan**
- Modifier la priorité d'un processus avec `renice`
- Gérer les signaux d'arrêt avec `kill`
- Surveiller les ressources système en temps réel avec `top`

---

##  Contenu

```
TP6-Gestion-Processus-Linux/
├── gestion-processus.pdf    ← Rapport complet avec captures d'écran
└── README.md
```

---

##  Commandes abordées

| Commande | Rôle |
|---|---|
| `ps -f` | Afficher les processus avec détails |
| `./script.sh &` | Lancer un processus en arrière-plan |
| `kill -19 <PID>` | Suspendre un processus (SIGSTOP) |
| `kill -15 <PID>` | Terminer proprement un processus (SIGTERM) |
| `kill -18 <PID>` | Reprendre un processus suspendu (SIGCONT) |
| `renice -n 19 -p <PID>` | Diminuer la priorité d'un processus |
| `nohup commande &` | Lancer un processus indépendant du terminal |
| `top` | Surveiller les ressources en temps réel |

---

##  Résumé des étapes

**Étape 1 — Script en arrière-plan**
- Création d'un script `sleep_script.sh` avec `nano`
- Lancement en arrière-plan avec `&`
- Inspection avec `ps -f` (PID, PPID, propriétaire, heure)
- Suspension avec `kill -19`

**Étape 2 — Test de connectivité**
- Ping vers Google en avant-plan puis arrière-plan
- Utilisation de `nohup` pour l'indépendance du processus
- Modification de priorité avec `renice`
- Analyse de la charge système via `top` (load average : 0.01, 0.03, 0.03)

---

##  Environnement

![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)