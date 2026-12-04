# Protocole OTA MusicRemote — proposition v1 (non activée)

Ce document prépare le client 30q10 ; il ne signifie pas que le client ou les signatures sont déjà validés.

- Cible proposée : `waveshare-esp32s3-7-800x480`.
- Trois canaux : stable, beta, development. Pas de basculement automatique.
- `channels.json` est une information publique de configuration, jamais une autorisation d'installation.
- Chaque manifeste actif sera une enveloppe JSON contenant `schema:1`, `payload_b64` et `signature_b64`. Le payload est le JSON UTF-8 exact, signé avant encodage base64. Signature ECDSA P-256 avec SHA-256, format ASN.1 DER. Aucune recanonicalisation du JSON.
- Champs proposés du payload : schema, channel, target, version, sequence (entier monotone par produit), size (octets du BIN), sha256 (64 caractères hexadécimaux), url (HTTPS), notes (texte court). Les champs nécessaires doivent être présents et strictement validés.
- Limite proposée de l'enveloppe : 4096 octets ; refuser troncature, champs invalides ou dupliqués, signature absente/invalide, version/canal/cible incohérents, downgrade distant ou image dépassant la partition inactive.
- Clé publique de confiance intégrée au firmware ; une clé récupérée du serveur ne peut pas remplacer cette ancre. Clé privée uniquement sur le PC de publication.
- HTTPS avec validation de certificat, redirections bornées, validation de chaque destination ; pas de désactivation TLS. Téléchargement dans la partition OTA inactive, contrôle de taille et SHA-256 avant sélection de boot. Validation ESP-IDF et rollback conservés. Confirmation tactile requise.
- Publication : déposer le binaire, vérifier sa disponibilité et son empreinte, signer le payload, puis publier le manifeste correspondant en dernier.
- Réseau, erreurs et fichiers absents : aucune installation. Les trois canaux restent désactivés pendant l'initialisation.

Le schéma définitif, la politique anti-rejeu et le format du client seront testés ensemble avant toute publication active. La signature applicative ne remplace pas Secure Boot matériel.
