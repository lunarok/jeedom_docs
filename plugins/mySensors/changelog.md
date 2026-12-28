# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- **Dépendances à réinstaller** : le plugin s'installe de nouveau avec les versions récentes de Node.js
- Nouveau réglage de l'heure envoyée aux nœuds : UTC (par défaut) ou heure locale
- Nouvelle option « Plusieurs passerelles » en mode « Réseau serveur » : les passerelles ESP32 ou ESP8266 sont distinguées par leur adresse IP. Relancer une inclusion après l'avoir activée
- Après une coupure, le démon essaie de se reconnecter sans limite
- Les nouveaux nœuds sont créés activés
- Un démon ou un Jeedom injoignable est signalé dans le log, et le démon ne s'arrête plus
- Retrait de l'ancien mode maître/esclave de la page de configuration
- Correction de l'envoi d'ordres par l'API JSON-RPC
- La clé API n'est plus écrite dans les logs

## Mars 2025

- Option pour créer ou non les commandes automatiquement (merci p-wieser)
- Logs de la passerelle plus détaillés, version de la librairie mise à jour pour tous les nœuds (merci p-wieser)
- Adaptations pour Jeedom 4.4 (merci Mips et hlehoux2021)

## Version mai 2021

Passage sur le moteur de dépendances du core 4.2
