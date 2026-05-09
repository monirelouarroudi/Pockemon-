# 🎮 Projet — Ta carte Pokémon

> Ouvre **VS Code** → crée un fichier → appelle-le **`pokemon.html`**  
> Sauvegarde avec `Ctrl + S` → recharge Chrome avec `F5` pour voir le résultat.

---

## Le résultat final

À la fin tu auras une vraie carte Pokémon avec :
- Le nom de ton Pokémon
- Son type
- Ses statistiques
- Ses attaques
- Ses couleurs personnalisées

---

## Le code de départ

> Copie ce code dans VS Code, puis **modifie tout** pour créer TON Pokémon !

```html
<style>

  body {
    background-color: #2c2c54;
    font-family: Arial;
    display: flex;
    justify-content: center;
    padding: 40px;
  }

  .carte {
    background-color: #f9ca24;
    border: 6px solid #f0932b;
    border-radius: 20px;
    padding: 30px;
    width: 320px;
    text-align: center;
  }

  .nom {
    font-size: 32px;
    font-weight: bold;
    color: #2c2c54;
    margin: 0 0 5px 0;
  }

  .type {
    background-color: #e55039;
    color: white;
    font-size: 16px;
    padding: 5px 20px;
    border-radius: 20px;
    display: inline-block;
    margin-bottom: 20px;
  }

  .emoji-pokemon {
    font-size: 100px;
    margin: 10px 0;
  }

  .stats {
    background-color: #2c2c54;
    border-radius: 12px;
    padding: 15px;
    margin: 15px 0;
    color: white;
    text-align: left;
  }

  .stats h3 {
    color: #f9ca24;
    margin: 0 0 10px 0;
    font-size: 16px;
  }

  .stat-ligne {
    font-size: 15px;
    margin: 6px 0;
  }

  .attaques {
    margin-top: 15px;
  }

  .attaques h3 {
    font-size: 16px;
    color: #2c2c54;
    margin-bottom: 10px;
  }

  .attaque {
    background-color: #e55039;
    color: white;
    font-size: 15px;
    padding: 8px 16px;
    border-radius: 10px;
    margin: 6px 0;
  }

  .pv {
    font-size: 18px;
    font-weight: bold;
    color: #e55039;
    margin-bottom: 5px;
  }

</style>

<!-- LA CARTE -->
<div class="carte">

  <!-- NOM ET TYPE -->
  <p class="nom">Pikachu</p>
  <span class="type">⚡ Électrik</span>

  <!-- L'EMOJI DU POKEMON -->
  <div class="emoji-pokemon">⚡</div>

  <!-- LES PV -->
  <p class="pv">PV : 60 / 60</p>

  <!-- LES STATISTIQUES -->
  <div class="stats">
    <h3>Statistiques</h3>
    <p class="stat-ligne">⚔️ Attaque : 55</p>
    <p class="stat-ligne">🛡️ Défense : 40</p>
    <p class="stat-ligne">💨 Vitesse : 90</p>
  </div>

  <!-- LES ATTAQUES -->
  <div class="attaques">
    <h3>Attaques :</h3>
    <div class="attaque">⚡ Tonnerre</div>
    <div class="attaque">⚡ Éclair</div>
  </div>

</div>
```

---

## ✋ À toi de tout changer !

### 1. Le nom
```html
<p class="nom">Pikachu</p>
```
> Remplace `Pikachu` par le nom de TON Pokémon inventé.

---

### 2. Le type
```html
<span class="type">⚡ Électrik</span>
```
> Choisis ton type et change l'emoji :

| Type | Emoji |
|------|-------|
| Feu | 🔥 |
| Eau | 💧 |
| Plante | 🌿 |
| Électrik | ⚡ |
| Glace | ❄️ |
| Combat | 🥊 |
| Dragon | 🐉 |
| Ténèbres | 🌑 |

---

### 3. L'emoji du Pokémon
```html
<div class="emoji-pokemon">⚡</div>
```
> Mets l'emoji qui ressemble le plus à ton Pokémon !

---

### 4. Les PV
```html
<p class="pv">PV : 60 / 60</p>
```
> Invente les PV de ton Pokémon. 100 ? 200 ? 999 ?

---

### 5. Les statistiques
```html
<p class="stat-ligne">⚔️ Attaque : 55</p>
<p class="stat-ligne">🛡️ Défense : 40</p>
<p class="stat-ligne">💨 Vitesse : 90</p>
```
> Mets tes propres chiffres entre 1 et 100.

---

### 6. Les attaques
```html
<div class="attaque">⚡ Tonnerre</div>
<div class="attaque">⚡ Éclair</div>
```
> Invente les noms de tes attaques !  
> Tu peux en ajouter une 3ème en copiant une ligne `<div class="attaque">`.

---

### 7. Les couleurs de la carte
```css
.carte {
  background-color: #f9ca24;
  border: 6px solid #f0932b;
}
```
> Change les couleurs selon le type de ton Pokémon :

| Type | Fond | Bordure |
|------|------|---------|
| Feu | `#e55039` | `#c0392b` |
| Eau | `#74b9ff` | `#0984e3` |
| Plante | `#55efc4` | `#00b894` |
| Électrik | `#f9ca24` | `#f0932b` |
| Glace | `#dfe6e9` | `#74b9ff` |
| Ténèbres | `#2d3436` | `#636e72` |

---

## 🎯 Défis bonus

### Défi 1 — Change le fond de page
```css
body {
  background-color: #2c2c54;
}
```
> Essaie `#1e3799` (bleu nuit) ou `#2d3436` (gris foncé).

---

### Défi 2 — Rends le titre plus grand
```css
.nom {
  font-size: 32px;
}
```
> Essaie `50px` pour un nom impressionnant !

---

### Défi 3 — Ajoute une 3ème attaque
> Copie cette ligne et colle-la juste en dessous de la dernière attaque :
```html
<div class="attaque">🔥 Ton attaque</div>
```

---

## 🧠 Ce qu'on a utilisé

| HTML | CSS |
|------|-----|
| `<div>` — boîte | `background-color` — fond |
| `<p>` — texte | `color` — couleur texte |
| `<span>` — mot stylé | `border-radius` — coins arrondis |
| `class="..."` — donner un nom | `font-size` — taille |
| | `padding` — espace intérieur |
| | `border` — bordure |
