**Courte description du projet**

Créer une application permettant de gérer les séances de tir dans le but de diminuer le délai d'organisation au plus court.
Elle gère trois rôles : Responsable tir, Directeur de tir, Militaire.

***

**Top 3**

-Créer séance de tir (Responsable tir)

-Publier séance de tir (Directeur de tir)

-S'inscrire à une séance de tir (Militaire)

***

le fichier de log est sur ../servers/payara-5.183/payara5/glassfish/domains/domain1/config/log/journal.log

***

**Tableau des engagements sur les résultats**

<table>
<tr><th>Fonctionnalité</th><th>Bénéfice</th><th>Préjudice</th><th>Complexité</th><th>Itération</th></tr>
<tr>
  <td>Créer séance de tir</td>
  <td>fort</td>
  <td>critique</td>
  <td>3</td>
  <td>1</td>
</tr>
<tr>
  <td>Publier séance de tir</td>
  <td>fort</td>
  <td>critique</td>
  <td>3</td>
  <td>1</td>
</tr>
<tr>
  <td>Consulter la liste de séances de tir publiées</td>
  <td>fort</td>
  <td>fort</td>
  <td>1</td>
  <td>1</td>
</tr>
<tr>
  <td>S'incrire à une séance de tir</td>
  <td>fort</td>
  <td>critique</td>
  <td>1</td>
  <td>1</td>
</tr>
<tr>
  <td>Importer dates de disponibilité d'un pas de tir</td>
  <td>moyen</td>
  <td>moyen</td>
  <td>2</td>
  <td>2</td>
</tr>
<tr>
  <td>Editer les documents préparatoires au tir</td>
  <td>moyen</td>
  <td>faible</td>
  <td>4</td>
  <td>2</td>
</tr>
<tr>
  <td>Editer le PV de tir</td>
  <td>faible</td>
  <td>faible</td>
  <td>4</td>
  <td>2</td>
</tr>
<tr>
  <td>Renseigner résultats du tir</td>
  <td>faible</td>
  <td>faible</td>
  <td>3</td>
  <td>3</td>
</tr>
<tr>
  <td>Consulter sa fiche (historique tir + aptitudes)</td>
  <td>faible</td>
  <td>faible</td>
  <td>2</td>
  <td>3</td>
</tr>
<tr>
  <td>Notifier les inscrits 48h avant la séance</td>
  <td>faible</td>
  <td>faible</td>
  <td>3</td>
  <td>3</td>
</tr>
<tr>
  <td>Se désinscrire d'une séance de tir</td>
  <td>faible</td>
  <td>faible</td>
  <td>1</td>
  <td>bonus</td>
</tr>
<tr>
  <td>Annuler une séance de tir</td>
  <td>faible</td>
  <td>faible</td>
  <td>2</td>
  <td>bonus</td>
</tr>
</table>