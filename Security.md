# Security and privacy · Sécurité et confidentialité

**Use fictitious test data only. / Utiliser uniquement des données fictives.** Keep private PDFs, API keys, access tokens and personal details out of Git, the Wiki and browser logs. / Ne jamais publier de documents privés, clés, jetons ou données personnelles dans Git, le wiki ou les journaux du navigateur.

| Role / Rôle | Scope / Périmètre |
|---|---|
| Guest / Visiteur | Public catalogue. In a configured sandbox, test checkout, contact requests and a limited confirmation using the original checkout reference. / Catalogue et, en test configuré, paiement, contact et confirmation limitée à la référence initiale. |
| Donor / Donateur | Own payment history, preferences, service requests and linked subscription portal. / Historique personnel, préférences, demandes et portail associé. |
| Investor / Investisseur | Only documents assigned to the verified account, via 60-second signed URLs. / Documents attribués au compte vérifié, via des liens signés de 60 secondes. |
| Editor / Éditeur | Campaign content, totals and publication. / Contenu, totaux et publication des campagnes. |
| Finance | Payment and refund records, CSV, reconciliation and allocations. / Paiements, remboursements, export, rapprochement et affectations. |
| Admin | Staff tools, profiles, leads, requests, observations and audit. Document ownership still applies. / Outils de gestion, profils, contacts, demandes, relevés et audit. L’attribution des documents reste obligatoire. |

## Payment checks · Contrôles de paiement

The checkout return page cannot prove settlement. Validate the original webhook signature, reject live events, compare currency and amount, and record each payment once. A repeated event must not increase the balance. Check refund status and current net amount before approving spending. Never enter real cards in the sandbox.

Le retour de paiement ne prouve pas l’encaissement. Vérifier la signature du corps original, refuser les événements réels, comparer devise et montant et enregistrer chaque paiement une seule fois. Un doublon ne doit pas augmenter le solde. Contrôler les remboursements et le solde net avant toute dépense. Aucune carte réelle en test.

## Data requests · Droits des personnes

With an account, use preferences to withdraw name publication or request erasure. An operator must verify identity, review legal retention obligations, check external processors and record completion. A request alone does not delete the data. The [worker schedule](https://github.com/Albagher/Faverton-3/wiki/Platform) determines when automated retention rules run.

Avec un compte, utiliser les préférences pour retirer le nom public ou demander l’effacement. Un opérateur vérifie l’identité, les obligations de conservation et les prestataires puis consigne le traitement. La demande seule ne supprime pas les données. La [planification](https://github.com/Albagher/Faverton-3/wiki/Platform#français) conditionne les purges.

## Incident reporting · Signalement

Check the [repository security policy](https://github.com/Albagher/Faverton-3/security/policy). Its template does not yet establish a response deadline or support matrix. Use private vulnerability reporting if available. Otherwise request a confidential channel from maintainers without disclosing sensitive details publicly. Include affected version, impact and redacted evidence. Revoke exposed keys promptly and review access logs.

Consulter la politique du dépôt. Le modèle actuel ne confirme aucun délai ni version prise en charge. Utiliser le signalement privé si disponible ou demander un canal confidentiel aux responsables. Indiquer version, impact et preuves expurgées. Révoquer rapidement les clés exposées et examiner les journaux.
