# Prospection LinkedIn : ton équipe de prospection Sales Navigator dans Claude

**Tu as Sales Navigator, mais tu fais défiler des listes de prospects sans savoir à qui écrire, ni quoi.**

Ce pack gratuit de **11 skills Claude en français** couvre toute la prospection Sales Navigator, du client idéal au rendez-vous :

| Étape | Skill | Ce qu'il fait |
|---|---|---|
| 1 | `icp-4-parties` | Ton client idéal en 4 parties : l'entreprise, la personne, le déclencheur, les exclusions |
| 2 | `recherche-sales-navigator` | Ton ICP traduit en filtres Sales Navigator et en recherche booléenne à coller |
| 3 | `signaux` | Les 6 signaux qui disent qui contacter cette semaine, et la recherche à sauvegarder |
| 4 | `score-leads` | Une note sur 100 pour chaque prospect, avec la raison |
| 5 | `fiche-compte` | Une page sur l'entreprise avant d'écrire un mot |
| 6 | `lecture-profil` | De quoi parle le prospect, ce qui a changé, par où l'aborder |
| 7 | `note-connexion` | Une invitation de moins de 200 caractères, basée sur une vraie raison |
| 8 | `inmail` | Un premier message court, simple et précis |
| 9 | `relances` | Les relances à J+3, J+7 et J+14 |
| 10 | `tri-reponses` | L'intention de chaque réponse et ta réponse prête |
| 11 | `suivi-pipeline` | Chaque prospect, son étape et sa prochaine action, dans un seul tableau |

**Claude prépare, tu envoies.** Aucun skill ne navigue sur LinkedIn, ne clique, n'envoie ni ne récupère de données à ta place : l'automatisation de LinkedIn est contraire à ses conditions d'utilisation et fait bannir des comptes. Tu colles ce que tu vois, Claude réfléchit et rédige.

---

## Ce qu'il te faut

- **Claude** (application Claude ou Claude Code).
- **LinkedIn Sales Navigator** (abonnement payant de LinkedIn) pour les filtres et les signaux. Les skills 1, 4 à 11 marchent aussi avec un compte LinkedIn classique.

## L'installer

### Le plus simple : demande à Claude

Colle ce lien dans Claude Code et écris : « Installe ces skills pour moi »
```
https://github.com/oneplugai/prospection-linkedin
```

### Claude Code, en plugin

```bash
claude plugin marketplace add oneplugai/prospection-linkedin
claude plugin install prospection-linkedin@oneplugai-prospection
```
Puis ouvre une nouvelle session Claude Code.

### Application Claude

Télécharge le dossier d'un skill (par exemple `skills/icp-4-parties`), compresse-le en .zip et ajoute-le dans Réglages, Capacités, Skills.

## Par où commencer

1. « Aide-moi à écrire mon client idéal en 4 parties. »
2. « Transforme-le en filtres Sales Navigator et en recherche booléenne. »
3. Colle les prospects que tu trouves : « Note-les et dis-moi qui contacter cette semaine. »
4. Pour chacun : « Écris la note de connexion », puis « l'InMail », puis « les relances ».
5. Quand ils répondent : « Trie ces réponses et prépare mes réponses. »

## Le hic, pour être honnête

- Sales Navigator est payant, et les noms de ses filtres changent selon la langue et la version : si tu ne trouves pas un filtre, demande à Claude son équivalent.
- Claude ne voit que ce que tu colles : plus tu lui donnes de contexte réel, meilleurs sont les messages.
- Aucun message n'est garanti de répondre : relis toujours avant d'envoyer, et ne contacte jamais quelqu'un qui a dit non.

## Licence

MIT. Fait par [OnePlugAI](https://oneplugai.com).
