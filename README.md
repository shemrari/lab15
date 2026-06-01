# LAB-15 — Analyse dynamique Android : inspection TLS/HTTPS et gestion du SSL Pinning
analyste : chemrari maroua

## Objectif global
Comprendre où et comment l’application valide TLS/SSL (dont le SSL pinning), puis appliquer des contournements (bypass) de manière ciblée avec Frida afin d’observer le trafic chiffré de façon contrôlée.

# Étape 1 — Installer Frida (PC) et démarrer frida-server (Android)

### 1.1 Installer Frida côté PC
<img width="372" height="79" alt="image" src="https://github.com/user-attachments/assets/a0bbb57a-e2c8-49d5-83a5-59cec55181a0" />
**Objectif :** mettre en place l’environnement PC nécessaire pour piloter l’instrumentation Frida.

### 1.2 Préparer ADB et l’appareil
<img width="305" height="54" alt="image" src="https://github.com/user-attachments/assets/5fd36b6c-5af9-4dab-bdd7-4cf777018226" />
**Objectif :** vérifier la connexion de l’appareil Android et s’assurer que les commandes ADB sont disponibles.

### 1.3 Déployer et lancer frida-server
<img width="302" height="29" alt="image" src="https://github.com/user-attachments/assets/510adf9d-10fa-41d7-9adc-25e2e1f45ac8" />
<img width="476" height="95" alt="image" src="https://github.com/user-attachments/assets/51cae38a-c30e-4877-afc0-74812fe34869" />
<img width="550" height="380" alt="image" src="https://github.com/user-attachments/assets/3cc7b88f-444e-4fed-939b-1adb8caa6a8e" />
**Objectif :** exécuter frida-server sur le téléphone pour permettre la connexion depuis le PC et l’injection des scripts.

## Étape 3 — Lancer l’app cible sous Frida
<img width="269" height="139" alt="image" src="https://github.com/user-attachments/assets/d637712a-8633-44ea-912b-b9e20db7fa51" />
**Objectif :** démarrer le processus applicatif instrumenté, afin que Frida puisse hook les méthodes TLS/SSL pertinentes.

## Étape 4 — Script « universel » Java pour bypass SSL pinning
<img width="365" height="116" alt="image" src="https://github.com/user-attachments/assets/8ac92c25-6c04-40f6-960b-a9bf21208bc2" />
**Objectif :** tenter un bypass générique du SSL pinning en interceptant les points de validation usuels côté Java.

## Étape 5 — Variantes et cibles spécifiques
<img width="365" height="116" alt="image" src="https://github.com/user-attachments/assets/a6e1d0a6-d3b0-4a3a-8e9d-1753e26d1ef1" />
<img width="595" height="967" alt="image" src="https://github.com/user-attachments/assets/1d0a51cb-d7ce-4798-9401-92ad915922be" />
**Objectif :** adapter le bypass aux composants réellement présents dans l’application (au lieu d’utiliser uniquement une approche universelle).

### 5.1 Identification des bibliothèques utilisées
Un script de reconnaissance des classes Java chargées en mémoire a permis de repérer les composants impliqués dans la sécurisation des connexions réseau et la validation TLS/SSL. Les résultats montrent notamment :

- **com.android.okhttp** : bibliothèque réseau utilisée pour établir des connexions HTTP/HTTPS.
- **CertificatePinner** : composant implémentant le **SSL pinning** au sein d’OkHttp.
- **javax.net.ssl.X509TrustManager** : interface Android responsable de la validation des certificats X.509.
- **TrustManagerImpl (Conscrypt)** : implémentation Android interne du gestionnaire de certificats.

**Objectif :** déterminer précisément quelles couches de vérification TLS sont actives dans l’application, afin d’éviter les hooks “au hasard”.

Ces observations indiquent que l’application n’utilise pas une seule stratégie de validation, mais une combinaison de contrôles à plusieurs niveaux. Cette superposition rend les attaques type Man-in-the-Middle (MITM) plus difficiles et augmente la résistance face à l’instrumentation dynamique.

### 5.2 Classification du mécanisme de protection
À partir des composants détectés, le mécanisme de défense peut être classé comme :

- **Double SSL Pinning (OkHttp + TrustManager Android)**

**Objectif :** comprendre la logique globale de protection afin d’agir couche par couche.

Cette architecture combine plusieurs contrôles indépendants pour empêcher l’utilisation de certificats non conformes aux attentes de l’application.

#### Couche 1 — OkHttp : CertificatePinner
Le composant **CertificatePinner** valide explicitement l’empreinte des certificats côté OkHttp. Même si Android accepte le certificat, la connexion est interrompue si l’empreinte ne correspond pas à celle configurée.

#### Couche 2 — Android : TrustManager (Conscrypt)
Le **TrustManager** système vérifie, à un niveau plus bas, la chaîne de certification, l’autorité de certification (CA) et l’intégrité du certificat fourni pendant le handshake TLS.

**Résultat :** l’association des deux couches renforce fortement la protection contre l’interception réseau et complique l’analyse dynamique.

### 5.3 Stratégie de contournement adaptée
Comme plusieurs mécanismes de validation sont actifs simultanément, une méthode de bypass “générique” s’avère souvent insuffisante ou instable. Une stratégie **modulaire et ciblée** est alors utilisée : neutraliser chaque couche indépendamment, tout en limitant les effets secondaires.

**Objectif :** obtenir un bypass fiable sans déclencher de comportements de défense.

#### Étape 1 — Contournement du CertificatePinner d’OkHttp
La première action consiste à intercepter :

- `CertificatePinner.check()`

**Objectif :** empêcher OkHttp d’effectuer sa vérification d’empreinte des certificats.

L’interception force la validation des connexions HTTPS sans exécuter les contrôles de pinning définis par l’application.

#### Étape 2 — Neutralisation du TrustManager Android
La seconde action cible le contrôle système en surchargeant :

- `checkServerTrusted()`
- `checkClientTrusted()`

**Objectif :** autoriser l’acceptation des certificats présentés pendant l’échange TLS, indépendamment de leur chaîne ou validité réelle.

Cette approche progressive réduit les effets indésirables et limite les risques de déclenchement par les mécanismes de protection intégrés.

### 5.4 Importance de l’approche ciblée
Les essais montrent qu’un bypass universel peut générer des instabilités ou activer des défenses supplémentaires. En pratique, les hooks génériques modifient parfois beaucoup de classes sensibles à la fois, ce qui augmente la probabilité de détection.

**Objectif :** minimiser la surface d’instrumentation.

Conséquences possibles :

- crash immédiat de l’application
- détection de l’instrumentation dynamique (anti-Frida)
- activation de protections natives via bibliothèques `.so`
- arrêt volontaire du processus (anti-tampering)
- blocage de certaines fonctionnalités réseau

Dans ce contexte, il est préférable d’utiliser une approche sélective : cibler uniquement les composants réellement impliqués dans le chemin TLS. Cela améliore la stabilité de l’analyse et diminue le risque de comportements anormaux.

### 5.5 Conclusion de l’étape
Cette phase confirme que la réussite d’un bypass SSL ne dépend pas uniquement d’outils comme :

- Frida
- OkHttp

Elle repose surtout sur une compréhension claire de l’architecture de sécurité de l’application.

**Points clés :**

- identifier au préalable les bibliothèques réellement utilisées
- traiter chaque mécanisme de validation individuellement
- éviter les hooks globaux qui peuvent déstabiliser l’application
- préférer une stratégie modulaire pour une meilleure discrétion et stabilité

Ainsi, l’analyse dynamique efficace d’une application protégée nécessite une adaptation continue des techniques de hooking en fonction des composants détectés et du comportement observé pendant l’exécution.


