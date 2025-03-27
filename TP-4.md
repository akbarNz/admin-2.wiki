# TP-4 : DNS Public

## 1. Configuration Questions

### Gestion des configurations
**Q: Quelle procédure de gestion des configurations votre groupe a-t'il choisi ?**  
R: Le bind mount

### Analyse du serveur Bind
**Q: Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?**

#### Observations
1. **Réponse DNS correcte**
    - Enregistrement A valide (216.58.214.68)
    - Statut NOERROR
    - Latence normale (63 ms)

2. **Requêtes récursives acceptées**
    - Flag rd présent
    - Flag ra actif
    - Résolution via autres serveurs DNS si nécessaire

3. **Écoute sur localhost**
    - Réponse depuis ::1#53(localhost)
    - Configuration locale uniquement

4. **Support EDNS**
    - Version: 0, UDP: 1232 octets
    - Permet fonctionnalités avancées (DNSSEC)

5. **TTL: 300 secondes**
    - Mise en cache pendant 5 minutes

#### Conclusions
- Résolveur récursif actif
- Écoute locale uniquement (sécurité)
- Mise en cache (TTL 300s)
- Support EDNS (performances)

### Configuration
**Q: Instructions de mise en œuvre et questions supplémentaires**

```bash
recursion no;          # Désactive la récursion
allow-query { any; };  # Autorise les requêtes
allow-transfer { none; }; # Bloque les transferts
allow-query-cache { none }; # Désactive les réponses cache
```

### Validation du serveur autoritaire
[Résultat Zonemaster](https://www.zonemaster.net/en/result/2489a71831a27cad)

## 2. DNSSEC

### 2.1 Analyse de configuration
```bash
# Affiche états des clés et enregistrements signés
rndc dnssec -status example.com

# Commandes de vérification
dig DNSKEY l2-2.ephec-ti.be @localhost  # Récupération KSK
dig +dnssec l2-2.ephec-ti.be @localhost # Vérification RRSIG
```

### 2.2 Validation clé publique
```bash
dig DNSKEY l2-2.ephec-ti.be @localhost | grep "257 3 13" | dnssec-dsfromkey -f - l2-2ephec-ti.be

# Résultat:
l2-2.ephec-ti.be. IN DS 32535 13 2 A618E16F538965155EECC425948F9212E8894EFD9911FD7A1989E442E6048610
```

l2-2.ephec-ti.be. IN DS 32535 13 2 A618E16F538965155EECC425948F9212E8894EFD9911FD7A1989E442E6048610
```
# 2.3. Tester la sécurisation d'une zone DNS

## 1. Outil en ligne

Utiliser les outils :
- https://dnssec-analyzer.verisignlabs.com/
- https://dnsviz.net

### État du domaine l2-2.ephec-ti.be

**🔹 Signature locale**
- Possède 1 DNSKEY avec signature RRSIG
- SOA et NSEC signés → DNSSEC fonctionne localement

**🔹 Chaîne de confiance**
- Zones parent (. → be → ephec-ti.be) sécurisées
- Pas d'enregistrement DS dans ephec-ti.be
- Domaine signé mais non chaîné avec la zone parente

## 2. Vérification avec dig

### Test de validation
```bash
dig +dnssec www.l2-2.ephec-ti.be
```
- Absence du flag AD : validation impossible (DS manquant)

### Analyse des clés
```bash
dig DNSKEY l2-2.ephec-ti.be
```
- CSK (Combined Signing Key) unique
- Remplace KSK (257) et ZSK (256)
- Politique DNSSEC : dnssec-policy default

### Vérification du statut
```bash
rndc dnssec -status l2-2.ephec-ti.be
```
Confirmation: "zone signing: yes" et "key signing: yes"

### Vérification de la chaîne DNSSEC
```bash
# Racine → .be
dig +dnssec DS be.
# .be → ephec-ti.be
dig +dnssec DS ephec-ti.be.
# ephec-ti.be → l2-2.ephec-ti.be
dig +dnssec DS l2-2.ephec-ti.be.
```

## 3. Vérification avec delv

```bash
delv ephec-ti.be
delv l2-2.ephec-ti.be
```
- Validation échoue pour l2-2.ephec-ti.be
- Cause : DS manquant dans ephec-ti.be

# 2.4. Configuration du résolveur DNSSEC

## 1. Directive dnssec-validation
```bash
options {
    dnssec-validation yes;  # Défaut BIND 9.12+
    # ou: dnssec-validation auto;
    # ou: dnssec-validation no;
};
```

## 2. Configuration des ancres de confiance

**Option recommandée : managed-keys**
```bash
managed-keys-directory "/var/named/dynamic";
```

**Alternative : trust-anchor manuel**
```bash
trusted-keys {
    "." 257 3 8 "AwEAAagAIKlVZ...";
};
```

## 3. Test de validation
```bash
dig +dnssec www.dnssec-failed.org
```
✅ Échec = validation active
🚫 Succès = validation inactive

# 3. Configuration du registrar DNSSEC

## 3.1 Procédure

1. Générer DS records (`dnssec-dsfromkey`)
2. Soumettre au registrar
3. Attendre propagation (24-48h)

## 3.2 Vérification
```bash
delv @8.8.8.8 l2-2.ephec-ti.be
dig +dnssec l2-2.ephec-ti.be @8.8.8.8
```