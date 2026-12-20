
le changement de langue ne détruit pas les éléments du composant `idf-viewer` qui portent les écouteurs, contrairement à ce qui se passe actuellement dans `obm-feed-yml`.

La raison principale est dans `updateLabels()` qui modifie le texte des éléments existants, mais ne reconstruit pas tout le Shadow DOM.

Il y a toutefois une petite subtilité concernant la légende.

# Les trois dispatchEvent()

Ils émettent tous les trois leurs événements depuis l'instance du composant elle-même (`this`).

Événement | Quand est-il émis ? | À quoi sert-il ?
-- | -- | --
idf-loaded | Après le chargement réussi d'un IDF | Signaler que le modèle est chargé
idf-error | Lorsqu'une erreur survient pendant le chargement | Signaler l'erreur
legend-data-changed | Lorsque les données de légende sont actualisées | Transmettre les informations nécessaires à la légende

Par exemple :
```
this.dispatchEvent(new CustomEvent('idf-loaded', {
  detail: { model },
  bubbles: true,
  composed: true
}));
```
Ici, `this` désigne `<idf-viewer>`, pas un élément interne de son Shadow DOM.

Même si on modifie le contenu interne du Shadow DOM, l'instance `<idf-viewer>` reste la même. 

Les écouteurs enregistrés sur elle ne sont donc pas affectés.

# Ce qui se passe lors du changement de langue

Dans le constructeur : 
```
this._onLocaleChanged = () => this.updateLabels();
```
Puis dans `connectedCallback()` :
```
document.addEventListener(
  "obm-locale-changed",
  this._onLocaleChanged
);
```
Le changement de langue appelle donc `updateLabels()` qui utilise notamment :

```
root.querySelectorAll("[data-i18n]").forEach((el) => {
  el.textContent = t(el.dataset.i18n);
});
```

Elle modifie le texte des éléments existants. Elle ne les détruit pas et ne recrée pas les boutons.

Il y a une exception locale : 
```
helper.replaceChildren(...)
```
Mais cela ne concerne que le contenu de l'élément `#helper`, qui affiche le message d'accueil. Aucun écouteur d'interaction n'est attaché à ses enfants.

# Et les écouteurs de l'interface ?

Le constructeur appelle :
```
this._initThree();
this._bindUI();
```

`_bindUI()` installe les écouteurs sur les boutons, cases à cocher, sélecteur, canvas, etc.

Or, lors du changement de langue : 
- `_initThree()` n'est pas rappelé ;
- `_bindUI()` n'est pas rappelé ;
- `this.shadowRoot.innerHTML = TEMPLATE` n'est pas réexécuté.

Les éléments restent donc en place et leurs écouteurs aussi.

C'est une différence fondamentale avec `obm-feed-yml` où on reconstruit tout le contenu avec `innerHTML`.

# La subtilité : `idf-legend`

`idf-legend.js` écoute `legend-data-changed` et possède son propre gestionnaire de changement de langue :
```
_onLocaleChanged = () => {
  this._render(this._viewer?.getLegendData() ?? null);
}
```

Et `_render()` reconstruit effectivement le contenu de la légende avec : 
```
this._panel.replaceChildren(zonesColumn, keysColumn);
```

Les cases à cocher sont recréées et leurs écouteurs sont réinstallés dans la même méthode : 
```
checkbox.addEventListener('change', () => {
  this._viewer?.setZoneVisible(zone.name, checkbox.checked);
});
```

Donc, même si la légende est reconstruite, elle reste fonctionnelle.

# Un petit détail à améliorer éventuellement

Dans `idf-viewer.js`, `updateLabels()` actualise les libellés de la barre d'outils, mais ne déclenche pas `_emitLegendData()`.

Ce n'est pas un problème pour `idf-legend`, puisqu'il écoute lui-même `obm-locale-changed` et récupère les données actualisées avec `getLegendData()`.

En revanche, si ON ajoute un autre composant qui dépend de `legend-data-changed`, il ne sera pas automatiquement informé du changement de langue.

On pourrait envisager d'ajouter à la fin de `updateLabels()` :`this._emitLegendData();`

Ce n'est pas indispensable dans l'architecture actuelle, mais cela rendrait le contrat événementiel plus complet.

# Ce qu'il faut retenir

`idf-viewer` illustre trois stratégies complémentaires : 
- Modifier les éléments existants : `updateLabels()` actualise les textes sans reconstruire l'interface.
- Reconstruire et rebrancher : `idf-legend` reconstruit son contenu et réinstalle les écouteurs.
- Émettre des événements depuis un objet persistant : les trois `dispatchEvent()` de `idf-viewer` sont émis depuis `this`, qui reste le même objet.

C'est cette distinction qui est importante pour organiser tes composants Web Components. Le changement de langue n'impose pas de reconstruire l'interface : il faut simplement choisir entre actualiser les textes existants et reconstruire une partie de l'interface en prenant soin de réinstaller ses écouteurs.