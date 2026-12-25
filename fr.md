# PageSafe PDF - Politique de confidentialité

PageSafe PDF (« PageSafe » dans l'application) s'appelait Invoice Check jusqu'à la version 1.0.1. C'est la même application.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · **Français** · [Italiano](it.md) · [Nederlands](nl.md) · [Polski](pl.md) · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Éditeur :** LongByte Software
**Dernière mise à jour :** 25 décembre 2026
**Contact :** longle.152.work@gmail.com

## Vos fichiers

PageSafe ouvre et modifie vos PDF, images et factures sur votre ordinateur. Les fichiers, le texte des pages, les mots de passe, les noms de fichiers, les noms de dossiers, les noms de fournisseurs, les montants, les coordonnées bancaires et les numéros de TVA ne sont jamais envoyés nulle part.

Certaines données sont enregistrées sur votre ordinateur, dans le dossier propre à l'application (`%APPDATA%\com.invoicecheck.app`) :

- les coordonnées bancaires que vous avez choisi de considérer comme fiables, par fournisseur ;
- les numéros et les totaux des factures que vous avez vérifiées, afin de repérer les doublons ;
- le nombre de fichiers que vous avez vérifiés ce mois-ci (formule Gratuite) ;
- vos paramètres ;
- les chemins des derniers fichiers ouverts (affichés comme fichiers récents ; vous pouvez vider la liste) ;
- les signatures que vous avez créées (sous forme d'images, pour pouvoir les réutiliser ; vous pouvez supprimer chacune d'elles dans l'application) ;
- les pages que vous avez numérisées et pas encore enregistrées en PDF, avec leur ordre, leurs rotations et leurs recadrages, afin qu'un plantage ne les fasse pas perdre (dans le dossier `scans`). Elles sont supprimées lorsque vous enregistrez le PDF ou supprimez la numérisation ;
- le dernier scanner et les derniers réglages de numérisation utilisés, et les scanners que vous avez ajoutés par adresse ;
- des copies des pièces jointes de factures issues des e-mails que vous avez vérifiés, afin de pouvoir les afficher. Elles sont supprimées au prochain démarrage de l'application.

La désinstallation de l'application supprime ce dossier.

## Numérisation

La numérisation se passe uniquement entre votre ordinateur et votre scanner. Tant que la vue de numérisation est ouverte, l'application demande à Windows quels scanners sont installés et demande à votre réseau local quels scanners s'y trouvent (une requête mDNS standard, visible par les appareils du même réseau). Elle communique ensuite directement avec le scanner que vous choisissez, pour lire ses possibilités, lancer la numérisation et recevoir les pages.

L'application se connecte uniquement à des adresses de votre réseau local. Elle refuse les adresses internet. Les pages numérisées vont du scanner à votre ordinateur et nulle part ailleurs. Avant que vous n'ouvriez la vue de numérisation, l'application ne cherche pas de scanners.

## Vérification de TVA en ligne (facultative, désactivée par défaut)

Si vous activez « Vérifier les numéros de TVA de l'UE en ligne (VIES) » (« Check EU VAT numbers online (VIES) ») dans les Paramètres, l'application envoie les numéros de TVA qu'elle trouve sur une facture au service VIES de la Commission européenne afin de savoir s'ils sont enregistrés. Rien d'autre n'est envoyé : ni fichier, ni montant, ni coordonnées bancaires. Consultez la [déclaration de confidentialité de VIES](https://ec.europa.eu/taxation_customs/vies/).

## Vérification de l'ABN en ligne (facultative, désactivée par défaut)

Si vous activez « Vérifier les ABN australiens en ligne (ABN Lookup) » (« Check Australian ABNs online (ABN Lookup) ») dans les Paramètres, l'application envoie les numéros d'entreprise australiens (ABN) qu'elle trouve sur une facture au service ABN Lookup de l'Australian Business Register, afin de savoir s'ils sont actifs et à qui ils appartiennent. Rien d'autre n'est envoyé. Consultez les [informations de confidentialité d'ABN Lookup](https://abr.business.gov.au/).

## Apparence des factures

Pour vous avertir lorsqu'une facture a un aspect différent des précédentes d'un même fournisseur, l'application enregistre, par fournisseur, le nom du programme qui a créé chaque facture, les noms des polices et le format du papier. Ces informations restent dans le dossier de l'application (ou dans votre dossier partagé), comme les autres données sur les fournisseurs.

## Ligne de commande (Pro)

La ligne de commande fonctionne comme l'application : elle lit des fichiers sur votre ordinateur et affiche ou enregistre le résultat sur votre ordinateur. Elle n'envoie rien.

## Dossier partagé (facultatif)

Si vous choisissez un dossier partagé dans les Paramètres, les coordonnées bancaires fiables, l'historique des factures et les notes de rappel sont enregistrés dans ce dossier, et non plus seulement sur cet ordinateur. Toute personne pouvant ouvrir ce dossier peut les lire. L'application ne transfère le dossier nulle part ; c'est votre service de synchronisation (par exemple OneDrive) qui le fait, selon ses propres conditions.

## Données d'utilisation anonymes (facultatives, désactivées par défaut)

L'application vous demande votre accord avant d'envoyer quoi que ce soit. Si vous acceptez, elle envoie des événements anonymes tels que « une vérification est terminée », « une vérification a échoué », « l'aperçu n'a pas pu s'ouvrir », « un PDF a été ouvert » (avec le nombre de pages), « un outil a été utilisé » (avec le nom de l'outil) ou « l'application a planté dans le fichier X, ligne Y ». Ils nous aident à trouver et à corriger les problèmes.

Chaque événement peut contenir : le nom de l'événement, la version de l'application, le paramètre de langue de Windows, un numéro de session aléatoire qui change à chaque démarrage de l'application, et de courts codes tels que la couleur du résultat, le type de fichier (par exemple `pdf`) ou un code d'erreur.

Les événements ne contiennent jamais de contenu de fichier, de nom de fichier, de chemin, de nom, de montant, ni de numéro bancaire ou fiscal. L'application supprime toute valeur qui ne ressemble pas à un court code avant l'envoi.

Les événements sont envoyés à Aptabase ([aptabase.com](https://aptabase.com)), hébergé dans l'UE ou aux États-Unis. Aptabase n'utilise ni cookies ni identifiants d'appareil.

Vous pouvez désactiver cette option à tout moment avec l'interrupteur « Envoyer des données d'utilisation anonymes » (« Send anonymous usage data ») en bas à gauche de l'application.

## Mises à jour

Les mises à jour proviennent du Microsoft Store. L'application peut demander au Store si une mise à jour existe. La déclaration de confidentialité de Microsoft s'applique à ce point.

## Achats

Les achats passent par le Microsoft Store. Nous ne voyons pas vos informations de paiement.

## Commentaires

Le bouton « Commentaires » (« Feedback ») ouvre votre propre application de messagerie avec votre message, votre note en étoiles, la version de l'application et la langue de l'application déjà renseignés. Rien n'est envoyé tant que vous n'avez pas appuyé sur Envoyer dans votre application de messagerie. Aucune facture ni aucun fichier n'est joint. Nous utilisons votre e-mail uniquement pour vous répondre et pour améliorer l'application.

Si les données d'utilisation anonymes sont activées, l'application enregistre aussi qu'un commentaire a été donné, avec uniquement la note en étoiles et le sujet (par exemple « idée »), jamais votre message.

Les évaluations et les avis passent par le Microsoft Store, selon les conditions de Microsoft.

## Enfants

PageSafe n'est pas conçu pour les enfants. Nous ne collectons pas sciemment de données concernant des enfants.

## Modifications

Si cette politique change, la nouvelle version sera publiée à cette adresse avec une nouvelle date.

## Contact

Des questions ? Écrivez à longle.152.work@gmail.com.
