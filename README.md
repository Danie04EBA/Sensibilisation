# Simulation Campagne de phishing ZE Telecom

Campagne de phishing simulé menée en interne par ZedSecure avec l'accord
de la direction, à des fins de **sensibilisation** des collaborateurs.

> ⚠️ Usage strictement interne et autorisé. Aucune donnée sensible n'est
> collectée : **les mots de passe ne sont pas enregistrés**.

## Objectif
Mesurer les réflexes des collaborateurs face à un mail piégé, puis les
sensibiliser aux signes du phishing via une page pédagogique et un quiz.

## Scénario
Fausse offre promotionnelle de fin d'année sur du matériel réseau
(routeurs, téléphones IP, switchs), relayée par le « service informatique ».
Appâts testés : offre inattendue, urgence, demande de connexion.

## Architecture
| Composant | Rôle |
|-----------|------|
| **GoPhish** (sur poste Windows du LAN) | Envoi des mails, fausses pages, suivi |
| **SMTP ZE authentifié** | Envoi via un compte interne (`<expediteur>@<domaine>`) |
| **DNS interne** | `<nom>.<domaine>` → IP LAN du poste GoPhish (rien d'exposé sur Internet) |
| **Landing page** | Faux portail de connexion (capture du clic uniquement) |
| **Page de sensibilisation + quiz** | Affichée après soumission (GitHub Pages) |

## Déroulé
1. Autorisation direction + périmètre défini.
2. Création du template mail, de la landing et du groupe cible dans GoPhish.
3. Envoi via le SMTP interne authentifié.
4. Les cibles cliquent → fausse page → redirection vers la page de sensibilisation.
5. Suivi des résultats (ouvertures, clics, soumissions) dans le dashboard GoPhish.
6. Débrief collectif (mail + réunion) pour toucher l'ensemble de l'équipe.

## Indicateurs suivis
- Taux d'ouverture
- Taux de clic
- Taux de soumission du formulaire
- Taux et délai de signalement

## Bonnes pratiques respectées
- Capture des mots de passe **désactivée**
- Infrastructure **non exposée sur Internet** (interne au LAN)
- Débrief sans « name and shame » — objectif pédagogique

## Prérequis
- GoPhish (serveur d'envoi + fausses pages)
- Un compte mail interne autorisé à l'envoi
- Un enregistrement DNS interne pointant vers le poste GoPhish
