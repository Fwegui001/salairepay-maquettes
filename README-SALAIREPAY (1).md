# 💰 SalairePay - Maquettes UX/UI

![Version](https://img.shields.io/badge/version-1.0.0-green.svg)
![Status](https://img.shields.io/badge/status-production--ready-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

> Plateforme SaaS de gestion de paie et wallet mobile pour TPE/PME en Côte d'Ivoire

---

## 🎯 Vue d'Ensemble

**SalairePay** est une solution complète de gestion de la paie et des services financiers pour les entreprises ivoiriennes. Cette démo interactive présente l'ensemble des interfaces utilisateur de la plateforme.

### ✨ Fonctionnalités Clés

- 📊 **Dashboard Entreprise** - Vue d'ensemble masse salariale et KPIs
- 💼 **Calculateur de Paie** - CNPS + ITS 2023 automatisé
- 💸 **Paiement des Salaires** - Workflow complet et sécurisé
- 💳 **Wallet Employé** - Portefeuille digital multi-services
- 🎯 **Services Financiers** - Avances, épargne, micro-assurance
- 📱 **Application Mobile** - Interface native iOS/Android

---

## 🚀 Démo Interactive

### **[👉 Ouvrir la Démo](salairepay-maquettes-complete.html)**

**Instructions :**
1. Téléchargez `salairepay-maquettes-complete.html`
2. Ouvrez-le dans votre navigateur
3. Naviguez entre les 6 écrans
4. Testez le calculateur de paie
5. Explorez le workflow de paiement

---

## 📸 Captures d'Écran

### 📊 Dashboard Entreprise
*Vue d'ensemble : 4 KPIs, liste employés, actions rapides*

### 💼 Calculateur de Paie
*Calcul automatique : CNPS (3 régimes) + ITS 2023 (6 tranches)*

### 💸 Paiement des Salaires
*Workflow sécurisé : sélection multi-employés, méthodes, validation*

### 💳 Wallet Employé
*3 wallets : Compte principal, Épargne 3%, Avances 1.5%*

### 🎯 Services Financiers
*8 services : CIE, SODECI, Mobile Money, Transferts P2P*

### 📱 Application Mobile
*Interface native : Solde, actions rapides, transactions*

---

## 🎨 Design System

### Palette de Couleurs
```
Vert Principal : #2C5F2D
Vert Clair : #97BC62
Or/Jaune : #F0B429
Succès : #10B981
Alerte : #F59E0B
Erreur : #EF4444
```

### Typographie
- **Headings/Numbers** : Space Mono (Monospace)
- **Body/Interface** : Sora (Sans-serif)

---

## 💻 Spécifications Techniques

### Calculateur de Paie Intégré

#### CNPS (3 Régimes)
- **Prestations Familiales** : 5.75% (plafonné 70K)
- **Accidents Travail** : 2-4% (non plafonné)
- **Retraite** : 0.55% + 7.7% (plafonné 1.6M)

#### ITS 2023 (6 Tranches)
```
0 - 75K : 0%
75K - 240K : 16%
240K - 420K : 21%
420K - 2.4M : 24%
2.4M - 8M : 28%
> 8M : 32%
```

#### RICF (Crédit Familial)
```
(Nb parts - 1) × 11 000 FCFA
```

---

## 📱 Responsive Design

| Device | Colonnes | Features |
|--------|----------|----------|
| Mobile | 1 | Navigation verticale |
| Tablet | 2 | Grilles adaptatives |
| Desktop | 4 | Toutes fonctionnalités |

---

## 🔧 Installation

### Fichier Standalone
```bash
# Télécharger
curl -O [url]/salairepay-maquettes-complete.html

# Ouvrir
open salairepay-maquettes-complete.html
```

### Server Local
```bash
# Python
python -m http.server 8000

# Node.js
npx serve
```

---

## 📚 Documentation

| Fichier | Description |
|---------|-------------|
| `salairepay-maquettes-complete.html` | Démo interactive (58 KB) |
| `HANDOFF-DEVELOPPEURS.md` | Specs techniques (28 KB) |
| `GUIDE-TRANSFERT-PRATIQUE.md` | Guide transfert dev (22 KB) |

---

## 🌍 Conformité

✅ Code du Travail CI 2023  
✅ CNPS (3 régimes)  
✅ ITS 2023 (nouveau barème)  
✅ e-CNPS compatible  
✅ BCEAO normes  
✅ WCAG 2.1 AA  

---

## 🚀 Roadmap

**Q1 2026** ✅ Maquettes UX/UI  
**Q2 2026** Backend API + DB  
**Q3 2026** App Mobile  
**Q4 2026** Services financiers  

---

## 📞 Contact

📧 contact@salairepay.ci  
💬 Slack #salairepay  
🐛 GitHub Issues  

---

**Fait avec ❤️ en Côte d'Ivoire 🇨🇮**

*Version 1.0.0 - 15 février 2026*
