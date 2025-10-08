# class-diagram-navigability
# 🧭 Navigabilité dans les diagrammes UML et mapping avec JPA

Ce document explique les **différents types de navigabilité** (`---->`, `<----`, etc.) utilisés dans les **diagrammes de classes UML**, et leur **correspondance en Java avec JPA/Hibernate**.

Exemple utilisé :
- `Donneur` → le donneur de sang  
- `Donation` → le don de sang

---

## 🟩 1️⃣ Aucun sens de flèche — Association **bidirectionnelle**
**UML :**
```
Donneur -------- Donation
```

**Signification :**  
Les deux classes se connaissent mutuellement.  
Chacune contient une référence vers l’autre.

**Base de données :**  
La table `Donation` contient une clé étrangère `donneur_id`.

**Code Java / JPA :**
```java
@Entity
class Donneur {
    @OneToMany(mappedBy = "donneur")
    private List<Donation> donations;
}

@Entity
class Donation {
    @ManyToOne
    @JoinColumn(name = "donneur_id")
    private Donneur donneur;
}
```

✅ Navigation possible dans les deux sens :
- `donneur.getDonations()`
- `donation.getDonneur()`

---

## 🟦 2️⃣ Flèche vers la droite — Association **unidirectionnelle (gauche → droite)**
**UML :**
```
Donneur ------> Donation
```

**Signification :**  
Seule la classe `Donneur` connaît `Donation`.  
`Donation` ne connaît pas `Donneur`.

**Base de données :**  
Une clé étrangère `donneur_id` sera créée dans la table `Donation` si on l’indique avec `@JoinColumn`.

**Code Java / JPA :**
```java
@Entity
class Donneur {
    @OneToMany
    @JoinColumn(name = "donneur_id")
    private List<Donation> donations;
}

@Entity
class Donation {
    // ne connaît pas Donneur
}
```

✅ Navigation possible uniquement depuis `Donneur` :
- `donneur.getDonations()`

---

## 🟨 3️⃣ Flèche vers la gauche — Association **unidirectionnelle (droite → gauche)**
**UML :**
```
Donneur <------ Donation
```

**Signification :**  
Seule la classe `Donation` connaît `Donneur`.  
C’est le cas le plus courant dans les relations JPA.

**Base de données :**  
La table `Donation` contient la clé étrangère `donneur_id`.

**Code Java / JPA :**
```java
@Entity
class Donneur {
    // ne connaît pas Donation
}

@Entity
class Donation {
    @ManyToOne
    @JoinColumn(name = "donneur_id")
    private Donneur donneur;
}
```

✅ Navigation possible uniquement depuis `Donation` :
- `donation.getDonneur()`

---

## 🟧 4️⃣ Double flèche — Association **explicitement bidirectionnelle**
**UML :**
```
Donneur <-----> Donation
```

**Signification :**  
Les deux classes se connaissent, comme dans le cas 1, mais le diagramme UML montre explicitement la double navigabilité.

**Base de données :**  
La table `Donation` contient une clé étrangère `donneur_id`.

**Code Java / JPA :**
```java
@Entity
class Donneur {
    @OneToMany(mappedBy = "donneur")
    private List<Donation> donations;
}

@Entity
class Donation {
    @ManyToOne
    @JoinColumn(name = "donneur_id")
    private Donneur donneur;
}
```

✅ Navigation possible dans les deux sens :
- `donneur.getDonations()`
- `donation.getDonneur()`

---

## 📋 Résumé

| Flèche UML | Type d’association | Sens de navigation | Côté propriétaire (FK) | Mapping JPA |
|-------------|--------------------|--------------------|------------------------|--------------|
| `--------` | Bidirectionnelle | Les deux classes | `Donation` | `@OneToMany(mappedBy)` + `@ManyToOne` |
| `------>` | Unidirectionnelle (gauche → droite) | De `Donneur` vers `Donation` | `Donneur` | `@OneToMany` + `@JoinColumn` |
| `<------` | Unidirectionnelle (droite → gauche) | De `Donation` vers `Donneur` | `Donation` | `@ManyToOne` |
| `<----->` | Bidirectionnelle explicite | Les deux classes | `Donation` | même que cas 1 |

---

📘 **Terme UML officiel à rechercher :**  
> 👉 *UML Association Navigability*
