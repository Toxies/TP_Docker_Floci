# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☐
## Objectif

Se mettre d'accord **avant de coder** sur tout ce qui est partagé entre les rôles.
Le contrat est rédigé dans `docs/CONTRAT.md` (par une PR qui ferme cette issue).

## À décider ensemble

- [ ] Noms : bucket S3, queue SQS (+ DLQ, `maxReceiveCount`), table DynamoDB et sa clé
- [ ] Format exact du message SQS (champs, types, exemple JSON)
- [ ] Format de l'item DynamoDB (champs, statuts possibles)
- [ ] Routes de l'API : méthode, chemin, codes de retour, corps de réponse
- [ ] Métriques Prometheus exposées par l'API et le worker
- [ ] Variables d'environnement communes et noms des Docker secrets
- [ ] Ports internes (API, métriques du worker)

## Validation

Chaque membre **commente cette issue** avec « ✅ validé pour le rôle <rôle> » et, si besoin,
ses remarques. L'issue n'est fermée qu'après le commentaire des 4 rôles.

- [x] API
- [x] Worker
- [x] Plateforme
- [x] CI & Ops
