# Terroir : spécification de construction, version 2.0

**Réserve ton ananas avant qu'il soit mûr.**

Porteur : Gaïus Chanis HONTONWAKOU. Date : 29 décembre 2026.

Ce document dit **exactement ce qu'il faut construire**. Il remplace les versions précédentes. Ce qui n'y figure pas n'est pas construit. Tout peut changer, mais seulement en modifiant ce document (voir section 14).

## 1. Le produit

Un visiteur explore une ferme fictive, choisit la parcelle d'ananas, réserve des paniers de la prochaine récolte, paie un acompte en mode test et suit sa réservation sans compte.

Projet personnel de démonstration : aucune exploitation réelle, aucune validation par des agriculteurs.

**Inclus :** une ferme, trois parcelles, un produit réservable, réservation, paiement test, suivi, administration, tests.

**Exclu :** plusieurs fermes, comptes clients, livraison, paiement du solde en ligne, argent réel, remboursement automatique, SMS, WhatsApp, e-mails, visite 360°, application mobile, multilingue.

## 2. Socle technique

| Élément | Choix |
|---|---|
| PHP | 8.3 minimum |
| Framework | Laravel 13 |
| Base | MySQL 8.4, moteur InnoDB |
| Administration | Filament 5 |
| Tests | Pest 4 |
| Vues | Blade |
| Plan interactif | React 19, compilé avec Vite |
| Paiement | FedaPay sandbox, paquet `fedapay/fedapay-php` |
| Langue | Français ; code et base en anglais |
| Fuseau | `Africa/Porto-Novo` |

Les versions exactes sont figées par `composer.lock` et `package-lock.json`, tous deux commités.

Variables d'environnement, listées sans valeurs dans `.env.example` : base de données, `FEDAPAY_SECRET_KEY`, `FEDAPAY_WEBHOOK_SECRET`, `FEDAPAY_ENVIRONMENT=sandbox`, `PAYMENT_DRIVER` (`fedapay` ou `fake`), identifiants de l'admin initial.

## 3. Base de données

Toutes les tables ont `id`, `created_at`, `updated_at`. Les montants sont des entiers non signés en FCFA.

| Table | Colonnes |
|---|---|
| `users` | name, email unique, password |
| `farms` | name, description, location_label |
| `crops` | name, slug unique, description, stages (json : `label`, `days`), source_url |
| `plots` | farm_id, crop_id, name, slug unique, svg_key unique, planted_at (date), observed_stage (nullable), is_published (bool) |
| `harvest_lots` | plot_id, total_quantity, unit_price, unit_weight_kg, estimated_available_at (date), status (`open`, `closed`) |
| `reservations` | reference unique, harvest_lot_id, customer_name, customer_phone, quantity, unit_price, total_amount, deposit_amount, status, tracking_token_hash unique, expires_at, confirmed_at (nullable) |
| `payments` | reservation_id, provider, provider_transaction_id (nullable, unique), amount, currency (`XOF`), status, needs_refund (bool), verified_at (nullable) |
| `activity_logs` | user_id (nullable), subject_type, subject_id, from_status, to_status, reason (nullable) |

Index sur `reservations(harvest_lot_id, status, expires_at)`.

`reference` : `TR-` suivi de 6 lettres majuscules ou chiffres aléatoires.

## 4. Règles métier

### 4.1. Prix et saisie

- Panier de 5 kg : 3 000 FCFA (fictif).
- Acompte : 30 % du total, soit 900 FCFA par panier. Solde : total moins acompte.
- Montants calculés par le serveur et copiés dans la réservation.
- `quantity` : entier de 1 à 5.
- `customer_name` : 2 à 80 caractères.
- `customer_phone` : 10 chiffres commençant par `01`. Les espaces et le préfixe `+229` sont retirés avant validation.
- Case obligatoire : « J'ai compris que cette ferme est fictive ».

### 4.2. Stock

`disponible = total_quantity - somme(confirmed) - somme(pending_payment avec expires_at futur)`

- Un seul lot `open` à la fois. L'admin refuse d'en ouvrir un second.
- Une seule réservation en attente par téléphone, vérifiée sous le verrou du lot.
- 5 créations par heure et par adresse IP.
- « Épuisé » se calcule quand le disponible vaut 0.

### 4.3. États

| Élément | États | Transitions permises |
|---|---|---|
| Réservation | `pending_payment`, `confirmed`, `expired`, `cancelled`, `to_refund` | pending → confirmed, expired, cancelled ; expired → confirmed, to_refund ; cancelled → to_refund |
| Paiement | `pending`, `successful`, `failed`, `refunded` | pending → successful, failed ; failed → successful ; successful → refunded |
| Lot | `open`, `closed` | dans les deux sens, par l'admin |

Toute autre transition est refusée. Chaque changement d'état est journalisé.

### 4.4. Créer une réservation

1. Ouvrir une transaction SQL.
2. Verrouiller le lot (`lockForUpdate`), avant toute autre lecture.
3. Vérifier lot ouvert, stock et téléphone.
4. Créer la réservation avec `expires_at = maintenant + 15 minutes`, puis valider.
5. Générer le jeton, garder le lien en session, rediriger vers `/suivi/{jeton}`.

### 4.5. Payer

Sur la page de suivi, le bouton « Payer l'acompte » est visible si la réservation est `pending_payment` et non expirée.

1. S'il existe un paiement `pending` avec une transaction FedaPay, réutiliser cette transaction.
2. Sinon, créer un paiement `pending`, puis la transaction FedaPay **hors transaction SQL**, et enregistrer son identifiant.
3. Rediriger vers la page de paiement FedaPay. L'adresse de retour est `/paiement/retour`, sans le jeton.

Si FedaPay ne répond pas (délai maximal 10 secondes) : afficher « Le paiement n'a pas pu démarrer. Votre réservation reste valable jusqu'à HH:MM. » et le bouton « Réessayer le paiement ».

Avec `PAYMENT_DRIVER=fake`, une page « Paiement simulé » propose Réussir ou Échouer. Ce mode affiche un bandeau et appelle le même service que le webhook.

### 4.6. Webhook

1. Lire le corps brut et l'en-tête `X-FEDAPAY-SIGNATURE`.
2. Vérifier avec `\FedaPay\Webhook::constructEvent`. Échec : répondre 400.
3. Traiter seulement `transaction.approved`, `transaction.declined` et `transaction.canceled`. Autres événements : répondre 200.
4. Relire la transaction par l'API FedaPay et vérifier identifiant, statut, montant et devise, avant de prendre le verrou.
5. Retrouver le paiement. Inconnu : répondre 200 et journaliser.
6. Dans une transaction SQL : verrouiller le lot en premier, relire réservation et paiement.
7. Paiement déjà `successful` ou `refunded` : ne rien faire.
8. Refus ou annulation : paiement `failed`, réservation inchangée.
9. Succès : appliquer le tableau, puis répondre 200.

| Au moment du succès | Résultat |
|---|---|
| En attente, dans le délai | `confirmed` |
| Délai dépassé, stock suffisant, lot ouvert | `confirmed` |
| Délai dépassé, stock insuffisant ou lot fermé | `to_refund`, `needs_refund` vrai |
| Réservation annulée | `to_refund`, `needs_refund` vrai |
| Réservation déjà `confirmed` ou `to_refund` | État inchangé, `needs_refund` vrai |

Avant d'écrire les tests, enregistrer un vrai message sandbox dans `tests/Fixtures`, après avoir remplacé les données personnelles. Voir la [documentation des webhooks](https://docs.fedapay.com/integration-api/en/webhooks-en).

### 4.7. Expiration

La commande `reservations:expire` s'exécute chaque minute. Elle passe à `expired` les réservations en attente dont le délai est dépassé. La relancer ne change rien. Le calcul du stock ne dépend pas d'elle.

## 5. Routes et écrans

| Méthode et adresse | Contenu |
|---|---|
| GET `/` | Titre, phrase de présentation, bouton « Explorer la ferme », trois étapes (explorer, réserver, retirer) |
| GET `/ferme` | Description, localisation fictive, explication de la démonstration |
| GET `/explorer` | Plan SVG et liste : nom, culture, stade, « Réservable » ou « À découvrir » |
| GET `/parcelles/{slug}` | Culture, stade, frise des stades ; pour le lot : prix, date estimée, stock, formulaire |
| POST `/reservations` | Création |
| GET `/suivi/{jeton}` | Référence, paniers, total, acompte, solde, date, état, heure limite, bouton de paiement, lien à conserver |
| POST `/suivi/{jeton}/payer` | Démarrage du paiement |
| GET `/paiement/retour` | « Vérification en cours », lien vers le suivi pris en session ; sans session : « Ouvrez votre lien de suivi » |
| POST `/webhooks/fedapay` | Exclu du CSRF |
| `/admin` | Filament |

Toutes les pages publiques portent le bandeau : **« Ferme fictive, démonstration. Aucun produit réel n'est vendu. »**

| Situation | Message |
|---|---|
| Stock épuisé | « Ce lot est épuisé. » |
| Lot fermé ou absent | « Les réservations sont fermées. » |
| Stock insuffisant | « Il ne reste que N paniers. » |
| Attente déjà en cours | « Vous avez déjà une réservation en attente avec ce numéro. » |
| Délai dépassé | « Cette réservation a expiré. » |
| `to_refund` | « Paiement reçu, mais la réservation ne peut pas être honorée. Un remboursement est à traiter. » |
| Page inconnue | « Page introuvable. » |

Les erreurs de formulaire s'affichent sous le champ et la saisie est conservée. Après l'envoi, le bouton est désactivé si JavaScript est actif.

## 6. Administration

| Écran | Affiche et permet |
|---|---|
| Ferme | Modifier la fiche |
| Cultures | Créer, modifier, étapes et source |
| Parcelles | Créer, modifier, publier, saisir le stade observé |
| Lots | Total, bloqués, confirmés, disponibles ; créer, ouvrir, fermer |
| Réservations | Lecture, filtre par état ; action « Annuler » (en attente seulement, motif obligatoire) |
| Paiements | Lecture, filtre « à rembourser » ; action « Marquer remboursé » (motif obligatoire) |

Interdits : supprimer une réservation ou un paiement ; déclarer un paiement réussi ; réduire `total_quantity` sous les paniers bloqués et confirmés.

Le remboursement se fait hors du site. « Marquer remboursé » passe le paiement à `refunded` et `needs_refund` à faux.

## 7. Cultures et données de démonstration

Les durées totales viennent des sources. **Le découpage en étapes est une convention fictive de la démo** et le site le dit.

| Culture | Source | Cycle de la démo | Étapes (jours) |
|---|---|---|---|
| Ananas | [FAO](https://www.fao.org/land-water/databases-and-software/crop-information/pineapple/fr/) : 1 à 2 ans pour la première récolte | 540 | Installation 60, croissance 300, floraison et fruit 150, maturation 30 |
| Maïs | [FAO](https://www.fao.org/land-water/databases-and-software/crop-information/maize/fr/) : grain précoce, 80 à 110 jours | 100 | Levée 20, croissance 30, floraison 30, maturation 20 |
| Manioc | [FAO Ecocrop](https://ecocrop.apps.fao.org/ecocrop/srv/en/cropView?id=1420) : 6 à 24 mois | 360 | Reprise 45, feuillage 135, grossissement des racines 150, maturation 30 |

Stade affiché : celui qui contient le nombre de jours écoulés depuis `planted_at` ; au-delà du cycle, « Prête à récolter ». Il est noté « estimé ». Si `observed_stage` est rempli, il s'affiche en plus, noté « observé (fictif) ».

Seeder, avec dates relatives au jour d'exécution :

| Donnée | Valeur |
|---|---|
| Ferme | « Ferme Ayélé », « Sud du Bénin (lieu fictif) » |
| Parcelle A | « Parcelle Soleil », ananas, plantée il y a 420 jours |
| Parcelle B | « Parcelle Pluie », maïs, plantée il y a 45 jours |
| Parcelle C | « Parcelle Terre », manioc, plantée il y a 200 jours |
| Lot | Parcelle A, 40 paniers, 5 kg, 3 000 FCFA, date = plantation + 540 jours, ouvert |

## 8. Design

| Élément | Valeur |
|---|---|
| Fond | `#FAF6EC` |
| Texte | `#1F2A1F` |
| Vert principal (texte blanc) | `#2F5D3A` |
| Accent ananas (texte foncé) | `#E0A526` |
| Erreur | `#A4342A` |
| Titres | Fraunces, hébergée sur le site, caractères latins |
| Texte courant | Police système |
| Largeur de référence | 360 px, puis 768 et 1 200 px |
| Cibles tactiles | 44 px minimum |

**Plan SVG :** vue de dessus, trois formes identifiées par `svg_key` (`a`, `b`, `c`), chemin d'accès et bâtiment dessinés. La parcelle active reçoit un contour épais et son nom. Un toucher ou la touche Entrée ouvre `/parcelles/{slug}`. Les liens de la liste restent présents sous le plan.

**Images :** une par culture, format WebP, moins de 80 Ko. Photos personnelles, dessins originaux ou licence compatible. Source et licence dans `CREDITS.md`.

## 9. Sécurité et qualité

- Jeton de suivi : 32 octets aléatoires, encodés pour l'URL ; base : SHA-256 seulement.
- Page de suivi : `noindex`, `Referrer-Policy: no-referrer`, aucun script tiers.
- Aucun secret dans Git ; journaux sans clé, jeton ni téléphone.
- La démo demande des données fictives. Avant tout usage réel : vérifier le Code du numérique du Bénin et les démarches APDP.
- Premier chargement sous 300 Ko transférés, hors images différées et services tiers.
- Clavier, libellés, contrastes ; aucune information par la couleur seule.
- La liste des parcelles et la réservation fonctionnent sans JavaScript.

## 10. Organisation du code

```
app/
  Enums/            ReservationStatus, PaymentStatus, LotStatus
  Services/         StockCalculator, ReservationService, PaymentService
  Payments/         PaymentGateway, FedaPayGateway, FakeGateway
  Http/Controllers/ Http/Requests/
  Console/Commands/ ExpireReservations
  Filament/
resources/views/    resources/js/farm-map/
tests/Feature/      tests/Concurrency/     tests/Fixtures/
```

Les contrôleurs n'écrivent jamais un état : ils appellent un service.

## 11. Tests

Sur MySQL, base `terroir_test`.

| Scénario | Attendu |
|---|---|
| Plus que le stock, plus de 5, lot fermé | Refus |
| Deux processus visent le dernier panier | Une seule réservation |
| Expiration relancée deux fois | Aucun effet en plus |
| Notification reçue deux fois | Un seul effet |
| Signature, montant ou devise faux | Rien ne change |
| Paiement tardif avec ou sans stock | `confirmed` ou `to_refund` |
| Paiement sur réservation annulée | `to_refund` |
| Second paiement réussi | `needs_refund` vrai |
| Échec de démarrage FedaPay | Message et nouvel essai |
| Retour navigateur sans notification | Toujours en attente |
| Mauvais jeton | 404 |
| Actions interdites à l'admin | Refus |

Contrôle manuel : parcours sans JavaScript, au clavier, sur un Android réel, avec connexion ralentie.

## 12. Lots de travail

Chaque lot fait une pull request.

| N° | Lot | Dépend de | Terminé quand |
|---|---|---|---|
| T01 | Installation, `.env.example`, contrôle automatique des tests | | `php artisan test` passe |
| T02 | Migrations, modèles, énumérations, seeder | T01 | Base créée et remplie |
| T03 | Stock et réservation | T02 | Tests de stock et concurrence |
| T04 | Expiration | T03 | Tests d'expiration |
| T05 | Maquettes Figma des écrans | | Écrans en 360 px et états |
| T06 | Administration | T02, T03 | Interdits testés |
| T07 | Gabarit et pages publiques | T02, T05 | Lisibles sans JavaScript |
| T08 | Formulaire et suivi | T03, T07 | Parcours sans paiement |
| T09 | Paiement simulé et règles de paiement | T08 | Tableau 4.6 testé |
| T10 | FedaPay et webhook | T09 | Paiement sandbox de bout en bout |
| T11 | Plan React | T07 | Clavier et toucher |
| T12 | Performance, accessibilité, sécurité | T08 à T11 | Section 9 vérifiée |
| T13 | Déploiement, README, vidéo | T12 | Démo publique |

**Planning :** semaine 1 : T01 à T06 ; semaine 2 : T07 à T11 ; semaine 3 : T12 et T13. En retard : retirer le plan React (T11), puis les fiches maïs et manioc.

**Hébergement :** PHP 8.3, MySQL, HTTPS public pour le webhook et tâche cron chaque minute. Le fournisseur sera choisi et écrit ici avant T13.

## 13. Contribuer

1. Lire ce document, puis réserver un lot auprès du porteur.
2. Travailler sur une branche `feat/T03-reservation`.
3. Faire des commits courts : `feat:`, `fix:`, `test:`, `docs:`.
4. Ouvrir une pull request avec : ce qui change, comment tester, captures si l'écran change.
5. Fusion après relecture par le porteur et tests au vert.

**Avec une IA :** lui donner la section concernée, pas tout le document. Demander le test avant le code. Ne rien fusionner qu'on ne sait pas expliquer. Ne jamais lui donner de clé secrète.

## 14. Modifier ce document

Ouvrir une demande qui dit quoi changer et pourquoi. Le porteur décide. Le document est modifié **avant** le code, avec une ligne ci-dessous.

| Version | Date | Changement |
|---|---|---|
| 1.0 | 29/12/2026 | Cadrage et règles validées |
| 1.1 | 29/12/2026 | Fusion, nouvel essai de paiement |
| 2.0 | 29/12/2026 | Spécification détaillée ; le paiement démarre depuis la page de suivi |

## 15. Terminé

La version 1 est terminée quand les lots T01 à T10, T12 et T13 sont fusionnés, les tests passent, et une personne extérieure réserve, paie en mode test et retrouve sa réservation sur son téléphone sans aide.
