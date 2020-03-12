**Courte description du projet**

Créer une application permettant de gérer les séances de tir dans le but de diminuer le délai d'organisation au plus court.
Elle gère trois rôles : Responsable tir, Directeur de tir, Militaire.

***

**Top 3**

-Créer séance de tir (Responsable tir)

-Publier séance de tir (Directeur de tir)

-S'inscrire à une séance de tir (Militaire)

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

**Tableau des technologies (à valider)**
<table style="width: 1038px;">
<tbody>
<tr style="height: 43px;">
<td style="width: 222px; height: 43px;">&nbsp;Liste des technologies</td>
<td style="width: 160.65px; height: 43px;">&nbsp;---------------------</td>
<td style="width: 259.35px; height: 43px;">&nbsp;----------------------------</td>
<td style="width: 161px; height: 43px;">&nbsp;---------------</td>
<td style="width: 114px; height: 43px;">&nbsp;----------</td>
<td style="width: 536px; height: 43px;">&nbsp;-------------------------</td>
</tr>
<tr style="height: 23px;">
<td style="width: 222px; height: 23px;">&nbsp;Fichier POM</td>
<td style="width: 160.65px; height: 23px;">&nbsp;---------------------</td>
<td style="width: 259.35px; height: 23px;">&nbsp;----------------------------</td>
<td style="width: 161px; height: 23px;">&nbsp;Projet Facets </td>
<td style="width: 114px; height: 23px;">&nbsp;----------</td>
<td style="width: 536px; height: 23px;">&nbsp;-------------------------</td>
</tr>
<tr style="height: 23px;">
<td style="width: 222px; height: 23px;">&nbsp;Technologie : </td>
<td style="width: 160.65px; height: 23px;">&nbsp;Version :</td>
<td style="width: 259.35px; height: 23px;">&nbsp;Justification :</td>
<td style="width: 161px; height: 23px;">&nbsp;Technologie :</td>
<td style="width: 114px; height: 23px;">&nbsp;Version:</td>
<td style="width: 536px; height: 23px;">&nbsp;Justification :</td>
</tr>
<tr style="height: 43px;">
<td style="width: 222px; height: 43px;">&nbsp;javaee-api</td>
<td style="width: 160.65px; height: 43px;">&nbsp;8.0</td>
<td style="width: 259.35px; height: 43px;">&nbsp;version qui a le meilleur ratio robustesse/popularit&eacute;</td>
<td style="width: 161px; height: 43px;">&nbsp;CDI</td>
<td style="width: 114px; height: 43px;">&nbsp;2.0</td>
<td style="width: 536px; height: 43px;">&nbsp;fondamental pour &eacute;conomiser des <br />lignes de code (pas de factories)</td>
</tr>
<tr style="height: 63px;">
<td style="width: 222px; height: 63px;">&nbsp;lombok</td>
<td style="width: 160.65px; height: 63px;">&nbsp;1.18.10</td>
<td style="width: 259.35px; height: 63px;">&nbsp;version la plus robuste afin d'&eacute;conomiser des lignes de codes&nbsp;</td>
<td style="width: 161px; height: 63px;">&nbsp;EJB Module</td>
<td style="width: 114px; height: 63px;">&nbsp;3.1</td>
<td style="width: 536px; height: 63px;">&nbsp;utiliser les EJB Session,Timer,Entity</td>
</tr>
<tr style="height: 103px;">
<td style="width: 222px; height: 103px;">&nbsp;validation-api</td>
<td style="width: 160.65px; height: 103px;">2.0.1 FINAL</td>
<td style="width: 259.35px; height: 103px;">&nbsp;version finale de l'API, s&eacute;curis&eacute;e et permettant d'&eacute;conomiser des<br />&nbsp;lignes de codes pour valider la saisie de texte c&ocirc;t&eacute; m&eacute;tier</td>
<td style="width: 161px; height: 103px;">&nbsp;JPA</td>
<td style="width: 114px; height: 103px;">&nbsp;2.1</td>
<td style="width: 536px; height: 103px;">&nbsp;persistance en base de donn&eacute;es, version 2.1 pour <br />l'utilisation de converters</td>
</tr>
<tr style="height: 83px;">
<td style="width: 222px; height: 83px;">&nbsp;primefaces</td>
<td style="width: 160.65px; height: 83px;">&nbsp;7.0</td>
<td style="width: 259.35px; height: 83px;">&nbsp;version contenant le moins de vuln&eacute;rabilit&eacute;s, utile pour <br />apporter un aspect design &agrave; l'application</td>
<td style="width: 161px; height: 83px;">&nbsp;JSF</td>
<td style="width: 114px; height: 83px;">&nbsp;2.3</td>
<td style="width: 536px; height: 83px;">&nbsp;d&eacute;veloppement d'application web, version 2.3 <br />plus optimis&eacute;e avec CDI</td>
</tr>
<tr style="height: 83px;">
<td style="width: 222px; height: 83px;">&nbsp;itextpdf</td>
<td style="width: 160.65px; height: 83px;">5.5.13.1</td>
<td style="width: 259.35px; height: 83px;">&nbsp;utile pour la g&eacute;n&eacute;ration de fichier PDF et &agrave; fait ces preuves <br />lors des diff&eacute;rents TP</td>
<td style="width: 161px; height: 83px;">&nbsp;Jakarta EE</td>
<td style="width: 114px; height: 83px;">&nbsp;8</td>
<td style="width: 536px; height: 83px;">&nbsp;Recommand&eacute; par les formateurs</td>
</tr>
<tr style="height: 23px;">
<td style="width: 222px; height: 23px;">&nbsp;commons-collections4</td>
<td style="width: 160.65px; height: 23px;">&nbsp;4.4</td>
<td style="width: 259.35px; height: 23px;">&nbsp;obligatoire pour le converter g&eacute;n&eacute;rique fournit par<br />&nbsp;les formateurs</td>
<td style="width: 161px; height: 23px;">&nbsp;JDK</td>
<td style="width: 114px; height: 23px;">&nbsp;11</td>
<td style="width: 536px; height: 23px;">&nbsp;Recommand&eacute; par les formateurs</td>
</tr>
<tr style="height: 23px;">
<td style="width: 222px; height: 23px;">&nbsp;log4j</td>
<td style="width: 160.65px; height: 23px;">&nbsp;1.2.17</td>
<td style="width: 259.35px; height: 23px;">&nbsp;version la plus &agrave; jour, utile pour journaliser</td>
<td style="width: 161px; height: 23px;">&nbsp;JVM</td>
<td style="width: 114px; height: 23px;">&nbsp;11</td>
<td style="width: 536px; height: 23px;">&nbsp;Recommand&eacute; par les formateurs</td>
</tr>
<tr style="height: 23px;">
<td style="width: 222px; height: 23px;">&nbsp;junit jupiter api</td>
<td style="width: 160.65px; height: 23px;">&nbsp;5.6.0</td>
<td style="width: 259.35px; height: 23px;">&nbsp;tests unitaires</td>
<td style="width: 161px; height: 23px;">&nbsp;Payara Server</td>
<td style="width: 114px; height: 23px;">&nbsp;5</td>
<td style="width: 536px; height: 23px;">&nbsp;serveur d'application, maintien &agrave; jour plus <br />fr&eacute;quent que glassfish</td>
</tr>
</tbody>
</table>
