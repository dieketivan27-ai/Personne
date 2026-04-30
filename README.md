# 👤 Test des Champs Static en Java

## 📌 Description
Ce projet illustre la différence entre les variables `static` et non `static` en Java.

## 🎯 Objectif
Comprendre :
- Le fonctionnement des variables de classe (`static`)
- Le fonctionnement des variables d’instance (non static)

## 🧱 Structure

### Classe Personne
- `nbInstances` (static) : compteur global du nombre d’objets créés
- `nbLocal` (non static) : compteur propre à chaque objet

## ⚙️ Fonctionnement

- À chaque création d’un objet :
  - `nbInstances` est incrémenté (compteur global)
  - `nbLocal` est incrémenté (compteur individuel)

## 🚀 Exemple

```java
Personne p1 = new Personne();
Personne p2 = new Personne();
Personne p3 = new Personne();
Personne p4 = new Personne();

System.out.println("(" + p4.nbLocal + ", " + Personne.nbInstances + ")");

✅ Résultat
(1, 4)
🧠 Interprétation
1 → chaque objet a son propre compteur
4 → total des objets créés
👨‍💻 Auteur

DIEKET ABY IVAN ERWIN TRINITE
