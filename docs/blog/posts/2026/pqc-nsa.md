---
title: "PQC"
authors:
  - vignemail1
date:
  created: 2026-12-03
  updated: 2026-12-03
tags:
  - crypto
categories:
  - crypto
---

# PQC, ou comment l'IA a élargi le scope du vulnérable

## La NSA conseille une transition immédiate vers la cryptographie post-quantique (PQC)

**Contexte :** 

La NSA demande aux propriétaires, opérateurs et fournisseurs de systèmes de sécurité nationale (NSS) d'**accélérer immédiatement** la [transition vers la cryptographie post-quantique](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).  
Retarder cette modernisation expose les informations sensibles, augmente les coûts et perturbe les systèmes critiques.

<!-- more -->

**Points clés :**

- Des entreprises ont divulgué de manière responsable des **découvertes récentes affectant la sécurité de certains systèmes cryptographiques actuellement utilisés** — en plus de la menace connue des ordinateurs quantiques.
- Les adversaires **collectent déjà des données chiffrées** pour les déchiffrer plus tard (_harvest now, decrypt later_).
- Les **signatures de firmware et les racines de confiance matérielles** posent un problème particulier : leurs algorithmes peuvent être impossibles à mettre à jour pendant la durée de vie du matériel, créant des vulnérabilités persistantes.

**Actions recommandées :**

1. Inventorier les dépendances cryptographiques (algorithmes à clé publique, signatures, validation de firmware)
2. Prioriser les signatures de firmware et racines de confiance résistantes au quantique
3. Exiger **CNSA 2.0** dans les acquisitions
4. Planifier la transition des équipements déployés (remplacement matériel si nécessaire)
5. Assurer l'**agilité cryptographique** (puissance, mémoire, capacité de mise à jour)
6. Suivre et rapporter les systèmes vulnérables

---

## Conséquences pour vos services HTTPS et SSH

### Ce qui est vulnérable

| Composant                      | Algorithme actuel          | Statut face au quantique |
| ------------------------------ | -------------------------- | ------------------------ |
| Échange de clés (TLS/SSH)      | ECDHE (X25519, P-256), RSA | ❌ Vulnérable (Shor)     |
| Certificats / authentification | RSA, ECDSA, Ed25519        | ❌ Vulnérable (Shor)     |
| Chiffrement symétrique         | AES-128                    | ⚠️ Affaibli (Grover)     |
| Chiffrement symétrique         | AES-256                    | ✅ Considéré sûr         |

Le point critique pour HTTPS et SSH est **l'échange de clés** : tout trafic TLS/SSH intercepté aujourd'hui pourra être déchiffré demain (_harvest now, decrypt later_). L'authentification (certificats, clés d'hôte) devient vulnérable dès qu'un ordinateur quantique puissant existe.

### Modifications à appliquer — HTTPS / TLS

1. **Activer l'échange de clés hybride post-quantique** :
   - Activer les groupes `X25519MLKEM768` (et éventuellement `SecP256r1MLKEM768`) dans votre serveur web (supporté par OpenSSL 3.5, BoringSSL, Nginx/HAProxy récents, Cloudflare, etc.)
   - Désactiver à terme les suites ECDHE pures
2. **Préparer les certificats post-quantiques** : suivre la disponibilité des certificats **ML-DSA** (SLH-DSA en backup) chez votre autorité de certification ; tester en interne.
3. **TLS 1.3 uniquement**, AES-256-GCM ou ChaCha20-Poly1305.
4. **Vérifier la compatibilité** : les handshakes hybrides produisent des messages plus gros → surveiller la fragmentation TCP, les MTU, les middleboxes (pare-feu, WAF, inspection TLS) qui peuvent casser les connexions.

### Modifications à appliquer — SSH

1. **Mettre à niveau vers OpenSSH 9.9+ / 10.x** et activer :
   ```
   KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
   HostKeyAlgorithms ssh-ed25519   # en attendant les clés PQC
   ```
   (OpenSSH 10.0 utilise déjà `mlkem768x25519-sha256` par défaut ; OpenSSH 10.1 émet un avertissement si la connexion n'utilise pas d'algorithme post-quantique.)
2. **Clés symétriques** : utiliser `aes256-gcm@openssh.com` ou `chacha20-poly1305`.
3. **Authentification** : les clés RSA/ECDSA/Ed25519 resteront sûres jusqu'à l'arrivée d'ordinateurs quantiques cryptanalytiques — c'est **moins urgent** que l'échange de clés, mais planifier la migration vers les signatures ML-DSA dès que SSH les supporte.

### Plan d'action pratique

1. **Inventaire** : scanner tous les endpoints TLS/SSH, versions de bibliothèques (OpenSSL, OpenSSH), algorithmes utilisés
2. **Test** : déployer `X25519MLKEM768` / `mlkem768x25519-sha256` sur des environnements pilotes
3. **Déploiement** : activer le mode hybride sur les serveurs exposés, par ordre de sensibilité des données (ce qui reste confidentiel > 10 ans en premier)
4. **Agilité** : veiller à pouvoir changer d'algorithmes par configuration, sans remplacement logiciel
5. **Fournisseurs** : exiger la feuille de route PQC (CNSA 2.0) pour tout nouvel équipement/logiciel

**Priorité absolue** : l'échange de clés hybride, car il protège rétroactivement le trafic déjà intercepté contre le déchiffrement futur.
