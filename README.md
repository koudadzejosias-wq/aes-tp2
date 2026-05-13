# Outil de Chiffrement AES-256 (Mode CBC)

Ce projet implémente un outil de chiffrement symétrique robuste utilisant l'algorithme **AES** en mode **CBC** (Cipher Block Chaining). 

## 🛡️ Caractéristiques de Sécurité
- **Algorithme** : AES-256 bits.
- **Mode** : CBC (Cipher Block Chaining).
- **Gestion des IV** : Génération d'un Vecteur d'Initialisation (IV) aléatoire unique via `os.urandom`.
- **Padding** : Norme PKCS7 pour atteindre la taille de bloc de 128 bits.

## 🚀 Utilisation
Le script permet de chiffrer et déchiffrer des messages textuels en garantissant la confidentialité des données.

### Installation des dépendances
```bash
pip install cryptography