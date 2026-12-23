# Cryptographie sur courbes elliptiques en Python

Projet de TIPE : arithmétique des courbes elliptiques, échange de clés Diffie-Hellman (ECDH) avec AES-CBC, et chiffrement EC-ElGamal.

> ⚠️ Projet à but pédagogique. Ne pas l’utiliser pour protéger des données réelles.

## Échange ECDH + AES

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A,B: Courbe et point de base G publics
    A->>B: Clé publique a·G
    B->>A: Clé publique b·G
    Note over A,B: Secret partagé ab·G, clé = SHA-256(abscisse)
    A->>B: IV et message chiffré (AES-CBC)
```

## Installation et lancement

Prérequis : Python 3.

```bash
git clone https://github.com/Lerinckx/ECC-Cryptography-Python.git
cd ECC-Cryptography-Python/Code
pip install -r requirements.txt
```

Démonstration EC-ElGamal :

```bash
python main.py
```

Démonstration ECDH + AES (lance d’abord celle d’EC-ElGamal) :

```bash
python -c "import main; main.simuler_chiffrement_DH_AES('Bonjour')"
```

## Organisation

| Fichier | Contenu |
|---|---|
| [`Code/ECC.py`](Code/ECC.py) | Classes `CourbeElliptique` et `Point`, arithmétique modulaire (dont Tonelli-Shanks) |
| [`Code/Chiffrement.py`](Code/Chiffrement.py) | Classes `DH_AES` et `EC_ElGamal` |
| [`Code/main.py`](Code/main.py) | Simulations entre Alice et Bob |
| [`Crypto_Lerinckx.pdf`](Crypto_Lerinckx.pdf) | Présentation du projet, dont Baby-step Giant-step |
| [`Demos.pdf`](Demos.pdf) | Démonstrations |

## Limites connues

- Les clés sont tirées avec `random`, qui n’est pas adapté à la cryptographie.
- AES-CBC est utilisé sans authentification des messages.
