# greenscore

> Une page vitrine en HTML/CSS autour de la notation RSE des entreprises.

![Haut de la page d'accueil : menu sur une ligne et titre « Le standard mondial pour les évaluations RSE » sur une photo de rizières en terrasses](captures/accueil-haut.jpg)

<table align="center">
  <tr>
    <td align="center">
      <img src="captures/tablette-haut.jpg" alt="Haut de la page sur tablette en paysage : logo EcoVadis, bouton Menu et titre sur la photo de rizières" height="360">
      <br>
      <em>Version tablette (iPad mini, paysage)</em>
    </td>
    <td align="center">
      <img src="captures/mobile-haut.jpg" alt="Haut de la page sur téléphone : logo EcoVadis, bouton Menu et titre sur la photo de rizières" height="360">
      <br>
      <em>Version mobile (iPhone 13)</em>
    </td>
  </tr>
</table>

[Voir la capture de la page entière (version ordinateur)](captures/accueil-complete.jpg)

## Le projet

**greenscore** est un exercice d'examen HTML/CSS : la reproduction de la page d'accueil (version française) du site d'EcoVadis, plateforme d'évaluation RSE (Responsabilité Sociétale des Entreprises).

Le nom résume le sujet de la page : attribuer un **score** de performance **durable** aux entreprises et à leurs fournisseurs.

## Contenu de la page

- Barre de navigation avec menus déroulants (Gamme de solutions, Évaluation RSE, Ressources, À propos, Blog)
- Bandeau d'accueil « Le standard mondial pour les évaluations RSE »
- Chiffres clés : 100 000+ entreprises, 175+ pays, 200+ secteurs d'activité
- Section « Pourquoi ? » : performance, gain de temps, marque et innovation
- Témoignage client
- Deux offres : faire évaluer ses fournisseurs / se faire évaluer
- Dernières actualités
- Appel à l'action « Prêt(e) à commencer ? »
- Pied de page avec liens et réseaux sociaux

## Structure

```
.
├── index.html         # page principale
├── base.css           # couleurs, liens, boutons, utilitaires flex
├── navigation.css     # barre de navigation et menus déroulants
├── mise-en-page.css   # en-tête, bandeau, images, pied de page
├── typographie.css    # polices, titres et textes (non lié à la page)
├── hero-img.jpg       # image du bandeau d'accueil
├── img/               # logos, icônes et pictogrammes
└── captures/          # captures d'écran de la page finale
```

## Lancer le projet

Aucune dépendance : ouvrez `index.html` dans un navigateur.

---

_Laureline_
