# VM Size Selector

Ce simulateur compare le coût de conserver des VM Azure v1, v2 ou v3 à celui d'une migration vers des tailles plus récentes. Il estime l'écart de coût après les hausses tarifaires prévues au **1er février 2027**.

## Lancer le simulateur

Ouvrez [index.html](./index.html) dans un navigateur. La page fonctionne hors ligne, sans installation ni compte Azure.

1. Sélectionnez la région Azure, le système d'exploitation (Linux ou Windows) et la taille de VM actuelle.
2. Renseignez le nombre de VM et leurs heures d'utilisation par mois (730 par défaut). Vous pouvez filtrer les cibles par processeur (Intel ou AMD) et ajuster les pourcentages de hausse.
3. Comparez les tarifs horaires et les totaux mensuels, avant et après la hausse. Dépliez **Comparaison des tailles candidates** pour consulter les autres options.

## Périmètre et hypothèses

Le simulateur couvre les familles sources D/DS v1, Dv2, DSv2, Av2/Amv2, F/Fs/Fsv2 et B v1, ainsi que les tailles v3 standard (Dv3, Dsv3, Ev3 et Esv3). Les variantes isolées ou à vCPU restreints et les autres séries v3 spécialisées sont hors périmètre. Il compare des tailles D/E v5 avec au moins autant de vCPU et de mémoire que la source, ainsi que des tailles B v2 pour les sources B v1 sous Linux. Parmi les candidates dont le tarif figure dans le relevé, il recommande la moins chère après hausse.

- **Tarifs** : prix publics en euros au paiement à l'usage, relevés via l'[API Azure Retail Prices](https://learn.microsoft.com/fr-fr/rest/api/cost-management/retail-prices/azure-retail-prices) le 17 décembre 2026 pour les v3 et le 4 décembre 2026 pour les autres tailles. Aucun tarif v3 n'a été relevé en Belgium Central. Les prix ne sont pas actualisés en direct et n'incluent ni remises contractuelles, ni réservations, ni Savings Plans.
- **Licences** : les tarifs affichés couvrent uniquement le calcul. Pour Windows, ils supposent l'usage d'Azure Hybrid Benefit et n'incluent pas la licence Windows.
- **Hausses simulées par défaut** : +25 % sur les sources v1/v2, sans hausse régionale. Les sources v3 et les cibles D/E v5 et B v2 prennent uniquement la hausse régionale (de 0 à 17 % par défaut). Le taux régional modifié s'applique à la fois à la source v3 et aux cibles. Vérifiez les avis Azure Service Health applicables à votre abonnement.
- **Disque temporaire** : sous Windows, une source avec disque temporaire ne peut être redimensionnée directement que vers une cible qui en possède aussi un. Sous Linux, la première option est la moins chère et la deuxième, si la source a un disque temporaire, est la moins chère d'une autre famille qui en possède un. Sinon, comme sous Windows, l'alternative privilégie un autre fabricant de processeur.
- **Coût mensuel** : tarif horaire × heures par VM et par mois × nombre de VM. L'économie ou le surcoût est calculé par rapport à la VM source **après** sa hausse.

Ce simulateur n'est pas un outil officiel de Microsoft. Avant de migrer, vérifiez la disponibilité et le quota de la cible dans la région, ses performances et sa compatibilité (dont la génération de VM et le disque temporaire). Pour les v3, voir le [guide Microsoft de migration vers les séries v5](https://learn.microsoft.com/fr-fr/azure/virtual-machines/sizes/lifecycle/sizes-v5-modernization-overview).

Le [tableau des retraits annoncés](./index.html#retraits) regroupe les séries sources couvertes dans Azure public. Les dates de retrait sont distinctes de la hausse tarifaire et des restrictions de déploiement ou de quota.

## Déploiement sur GitHub Pages

Le [workflow GitHub Actions](./.github/workflows/pages.yml) vérifie que la page existe et n'est pas vide sur les pull requests vers `main`, sans la publier. Une fois GitHub Pages activé, chaque push sur `main` publie uniquement [index.html](./index.html), sans compilation ni secret à configurer.

1. Dans **Settings → Pages**, choisissez **GitHub Actions** comme source sous **Build and deployment**.
2. Poussez la page et le workflow sur `main`, ou fusionnez la pull request qui les ajoute.
3. Dans **Actions**, ouvrez l'exécution réussie de **CI/CD GitHub Pages** pour obtenir l'URL du site. Pour relancer le déploiement, utilisez **Run workflow** sur `main`.

Le site et les données intégrées à la page sont publics, même si le dépôt reste privé. Pour un dépôt personnel privé, [GitHub Pro est nécessaire](https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Licence

[MIT](./LICENSE).
