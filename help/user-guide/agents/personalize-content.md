---
title: Personnaliser le contenu d'un e-mail par persona
description: Utilisez les compétences de Personalization de contenu dans Marketo Optimizer pour transformer un e-mail en variantes basées sur les personas et basées sur les données. Personnaliser ou analyser des e-mails.
TQID: 'https://experienceleague.adobe.com/9fa1wfsHH6h46jJ-slLxMpB6fud1VHgmiWxbao-bWvo'
product_v2:
  - id: a8deb403-4b0c-4f5a-95c6-5e5bedc292ed
    internal-label: Marketo Optimizer
feature_v2:
  - id: 1650dadf-b034-5ac9-a309-77ad1e2f5035
    internal-label: Chat Interface
  - id: 46e599c6-e20f-5f67-9824-93415016f66b
    internal-label: Audiences
  - id: 64b90904-e4f0-5c1b-a871-8c6a40b204a1
    internal-label: Journeys
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 2c26dd06e5aad24308b3220ab2e276fbe8773730
workflow-type: tm+mt
source-wordcount: '1440'
ht-degree: 0%
---

# Personnaliser le contenu des e-mails par persona

La compétence _Personalization de contenu_ transforme un e-mail en variantes basées sur les rôles et basées sur les données. Vous n’avez donc pas à créer un e-mail distinct pour chaque audience. Au lieu d’envoyer un message après un événement, cette compétence résout votre audience en [personnages dérivés](../audiences/personas.md), fait apparaître les informations et génère des variantes personnalisées. Chaque variante est enregistrée en tant que contenu conditionnel dans un seul e-mail. Ainsi, chaque personne reçoit automatiquement la version qui correspond à son persona lorsqu’un parcours l’envoie.

* **Compétences** - `content-personalization`
* **Appel** - Dans l’interface de [conversation](./chat-interface.md), décrivez une audience cible pour un nouvel e-mail ou sélectionnez **[!UICONTROL Personnaliser l’e-mail]** ou **[!UICONTROL Analyser l’e-mail]** dans le menu _Plus_ d’un brouillon d’e-mail [dans l’arborescence des programmes](../marketing/email-channel.md#personalize-analyze)
* **Lit à partir de / écrit dans** - [!DNL Marketo Optimizer]

## Principaux concepts {#key-concepts}

| Terme | Définition |
| --- | --- |
| **Cohorte Persona** | Groupe de personnes qui partagent un [persona dérivé](../audiences/personas.md), tel que _CXO/EVP_ ou _Contributeur individuel_. |
| **Segment** | Groupe de personnes défini selon n’importe quel critère, comme une personne, un secteur ou un niveau d’engagement. Une cohorte de personnages est un segment défini spécifiquement par des personnages dérivés partagés. |
| **Groupe cible** | L’audience que vous décrivez en langage naturel. La compétence la résout en cohortes de personas correspondantes. |
| **Insight** | Une conclusion basée sur les données à propos du message, du positionnement ou du ton qui fonctionne le mieux pour une cohorte de personas, tirée de vos propres données. |
| **Variante** | Version personnalisée des sections d’e-mail que vous avez choisi de personnaliser, générée pour une cohorte de personas. |
| **E-mail personnalisé par l’IA** | E-mail unique enregistré qui regroupe chaque variante sous la forme de [blocs de contenu conditionnel](../content/conditional-content.md). |
| **Audit des e-mails** | Analyse d’un e-mail existant par rapport à chacun de vos segments de groupe cible, montrant ce qui résonne et ce qu’il faut améliorer pour chaque profil avant de le personnaliser. |

## Conditions préalables {#prerequisites}

* Accès à [!DNL Marketo Optimizer] avec [!DNL CX Coworker] activé.
* [Les personnages dérivés](../audiences/personas.md) ont été résolus dans vos données. La compétence s’appuie sur ces classifications pour créer des cohortes de personas. La prise en charge des personas personnalisés est prévue pour une version ultérieure.
* Suffisamment de données historiques pour obtenir des informations. Si les informations ne sont pas disponibles pour une cohorte de personas, la compétence vous indique que les données sont insuffisantes et se replie sur les bonnes pratiques générales pour cette personne.
* Un [modèle d’e-mail](../content/templates.md) ou un brouillon [e-mail](../marketing/email-channel.md) existant dans un programme.
* Un parcours de [personne](../marketing/person-journeys.md) contenant le nœud d’action _Envoyer un e-mail_ utilisé pour diffuser l’e-mail personnalisé.

## Création et personnalisation d’un e-mail à partir d’un modèle {#create-personalize-from-template}

Ce flux crée un nouvel e-mail et le personnalise dans la même conversation.

1. **Appeler la compétence `/content-personalization`** dans l’interface de conversation [!DNL Coworker].

1. **Fournissez le contenu.**

   Chargez un résumé du contenu ou décrivez le contenu de votre choix en langage naturel.

1. **Sélectionnez un modèle** dans votre bibliothèque [de modèles](../content/templates.md).

1. **Examinez le brouillon.**

   [!DNL Coworker] mappe votre contenu au modèle et génère un e-mail de brouillon. Vous pouvez effectuer des modifications de texte de base en ligne.

   >[!WARNING]
   >
   >Seules les modifications de texte de base sont disponibles en ligne lors de la création. Pour des modifications avancées, enregistrez l’e-mail et ouvrez-le dans l’[espace de conception visuelle](../content/email-authoring.md).

1. **Décrire le groupe cible** en langage naturel.

1. **Examinez les cohortes de personas résolues**.

   [!DNL Coworker] examine vos données et renvoie les cohortes de persona qui correspondent à votre description, avec un nombre pour chacune d’elles. Modifiez la description du groupe cible et réessayez si nécessaire.

1. **Confirmez le groupe cible**.

   Ensuite, [!DNL Coworker] récupère des informations pour chaque cohorte de personas résolue.

1. **Sélectionnez les sections à personnaliser**, telles que l&#39;objet ou une section de corps, et passez en revue les variantes générées.

   Régénérez une variante si elle n’est pas appropriée. Le nombre de cohortes de personnages n’est pas fixe. Cela dépend de votre groupe cible et de vos données.

1. **Enregistrez l’e-mail**.

   Toutes les variantes sont stockées dans un seul e-mail personnalisé d’IA, et non dans des e-mails distincts.

<!-- screenshot: Coworker chat panel showing the resolved persona cohorts with counts, and the "Personalized variants" review grid -->

## Analyse d’un email existant {#analyze-existing-email}

L&#39;outil _Analyser_ est disponible uniquement pour les brouillons d&#39;e-mails. Une fois qu’un e-mail est publié, il ne peut pas être modifié. Dans l&#39;arborescence des programmes, cliquez sur l&#39;icône _Plus_ (**...**) à côté d’un brouillon [e-mail](../marketing/email-channel.md#manage-emails) et choisissez **[!UICONTROL Analyser l’e-mail]**.

![Menu Plus de l&#39;arborescence des programmes](../marketing/assets/email-tree-more-menu.png){width="400"}

Pour exécuter un audit d’e-mail :

1. **Décrivez le groupe cible** pour lequel vous souhaitez effectuer une personnalisation, en termes de personnage.

   Par exemple, _Personnes dans des rôles marketing_ ou _Personnes dans des fonctions de leadership_.

1. **Vérifier l&#39;audit des e-mails.**

   [!DNL Coworker] résout votre description en segments de persona et affiche une carte **Audit des e-mails** répertoriant chaque segment, puis examine l’e-mail par rapport à chacun pour mettre en évidence ce qui résonne et ce qu’il faut améliorer.

1. [!DNL Coworker] demande ce qu&#39;il faut faire ensuite, y compris **[!UICONTROL Voir l&#39;audit section par section]** et **[!UICONTROL Personnaliser cet e-mail]**.

1. Sélectionnez **[!UICONTROL Voir l’audit section par section]** pour ouvrir une vue **_Analyse des e-mails_** avec un sélecteur de persona et des recommandations spécifiques pour chaque section.

   Chaque section indique le nombre de modifications recommandées et chaque persona indique un nombre de recommandations, tel que `4 recommendations for SVP/VP`. Vous pouvez également appliquer les recommandations directement en saisissant _personnaliser_ dans le chat.

1. Dans l’audit, sélectionnez **[!UICONTROL Personnaliser cet e-mail]** pour appliquer les informations et générer des variantes.

   Voir la section suivante, [_Personnaliser un e-mail existant_](#personalize-existing-email).

<!-- screenshot: Email analysis view with persona selector, per-section "N changes" badges, and "what needs work" recommendations -->

## Personnaliser un email existant {#personalize-existing-email}

Sélectionnez **[!UICONTROL Personnaliser l&#39;e-mail]** dans le menu _Plus_ d&#39;un brouillon d&#39;e-mail dans l&#39;arborescence des programmes, ou continuez à partir d&#39;un [audit d&#39;e-mail](#analyze-existing-email), pour personnaliser un e-mail que vous avez déjà créé.

1. **Examinez les cohortes de personas résolues.**

   [!DNL Coworker] examine vos données et renvoie les cohortes de persona qui correspondent à votre description, avec un nombre pour chacune d’elles. Modifiez la description du groupe cible et réessayez si nécessaire.

   Si vous êtes arrivé à cette étape à partir d&#39;un audit d&#39;e-mail, [!DNL Coworker] continue directement à partir des informations d&#39;audit.

1. **Sélectionnez les sections à personnaliser** dans l&#39;aperçu de l&#39;e-mail, telles que l&#39;objet et les sections de contenu spécifiques, puis confirmez.

1. **Examinez les variantes générées.**

   Les variantes peuvent également différer selon le secteur, par exemple un PDG dans les services de santé par rapport aux services financiers. [!DNL Coworker] présente une grille de **[!UICONTROL variantes personnalisées]**, une carte par cohorte de persona, avec un objet, un titre, un corps et une option **[!UICONTROL Aperçu]**.

   Sélectionnez l’icône _Informations_ sur une carte pour afficher l’insight de cette variante (le persona sur lequel elle repose et l’insight d’engagement qui l’a informée) et régénérer une variante si nécessaire.

   Vous pouvez filtrer la grille par persona.

1. **Enregistrez la visionneuse.**

   Cliquez sur **[!UICONTROL Enregistrer]** et confirmez. [!DNL Coworker] confirme que l’e-mail est désormais disponible dans la bibliothèque d’IA, puis demande s’il faut appliquer les modifications à l’e-mail d’origine également, ce qui le met à jour.

<!-- screenshot: "Personalized variants" grid showing persona cards with subject, headline, body, Preview, and the info-icon insight tooltip -->

## Sortie enregistrée et utilisation dans un parcours {#saved-output}

Quel que soit le flux à partir duquel vous commencez, la personnalisation génère un seul _e-mail personnalisé par l’IA_ stocké dans la bibliothèque d’IA. L’e-mail contient [du contenu conditionnel](../content/conditional-content.md) blocs saisis par des personas. Pour modifier les sections, l’ouvrir dans l’[espace de conception visuelle](../content/email-authoring.md) et prévisualiser la résolution de chaque bloc saisi par une personne, utilisez **[!UICONTROL Simuler du contenu]**.

Le système ajoute un e-mail personnalisé par l’IA à un parcours différemment d’un e-mail provenant de l’arborescence du programme. Vous la sélectionnez dans la bibliothèque d’IA au sein du nœud _Envoyer un e-mail_, définissez une configuration de canal et elle est publiée lorsque vous publiez le parcours.

1. Dans la zone de travail de parcours, sélectionnez ou ajoutez un nœud [_Prendre une action_](../marketing/action-nodes.md#add-an-action-node) et définissez **[!UICONTROL Sélectionner une action]** sur **[!UICONTROL Envoyer un e-mail]**.

1. Sous _[!UICONTROL Source d’e-mail]_, sélectionnez **[!UICONTROL Utiliser un e-mail personnalisé par l’IA]**, puis cliquez sur **[!UICONTROL Sélectionner un e-mail]**.

   ![Agir - Envoyer un e-mail - Utiliser un e-mail personnalisé par l’IA](../marketing/assets/person-action-node-email-source-personalized.png){width="450"}

1. Dans la boîte de dialogue _[!UICONTROL Sélectionner un e-mail généré par l’IA]_, cochez la case de l’e-mail souhaité, puis cliquez sur **[!UICONTROL Sélectionner]**.

   La boîte de dialogue répertorie les e-mails enregistrés dans la bibliothèque d’IA.

   ![Sélectionner une boîte de dialogue d’e-mail générée par l’IA](../marketing/assets/person-action-node-email-select-ai-generated.png){width="450" zoomable="yes"}

1. Dans les propriétés du nœud, cliquez sur **[!UICONTROL Modifier l&#39;e-mail]**.

   Le nœud affiche désormais le nom de l’e-mail, qui s’affiche sous le parcours dans l’arborescence des programmes avec une icône rouge, car il n’est pas encore publié.

1. Dans l’onglet **[!UICONTROL Actions]**, sélectionnez la **[!UICONTROL configuration du canal e-mail]**.

   Cette configuration est requise avant la publication du parcours.

   ![Onglet Actions avec la configuration du canal e-mail et l’e-mail dépublié sous le parcours dans l’arborescence des programmes](../marketing/assets/person-action-node-email-ai-channel-configuration.png){width="700" zoomable="yes"}

1. Revenez au parcours et [publiez-le](../marketing/person-journeys.md#publish).

Lorsque le parcours est publié, l’e-mail personnalisé par l’IA est publié avec celui-ci et son icône sous le parcours dans l’arborescence des programmes passe de rouge à vert. Si l’icône ne change pas immédiatement, actualisez l’arborescence des programmes.

![Icône e-mail verte affichée après la publication du parcours](../marketing/assets/person-action-node-email-ai-published.png){width="350"}

## Comportement au moment de l’exécution {#run-time-behavior}

Vous sélectionnez l’e-mail personnalisé IA unique dans le parcours, et non une variante par audience. Lorsque le parcours s’exécute, l’e-mail est automatiquement résolu sur la variante correspondant au persona de chaque destinataire. Vous ne choisissez pas de variante par destinataire.

## Limites {#limitations}

| Limite | Détail |
| --- | --- |
| **Personnages personnalisés** | Pas encore pris en charge. Les compétences classent les cohortes de personnages à partir de [personnages dérivés prêts à l’emploi](../audiences/personas.md) uniquement. |
| **Données insuffisantes pour les informations** | Si vos données ne prennent pas en charge une insight pour une cohorte de personas, la compétence l’indique et se réfère aux bonnes pratiques générales pour cette personne. |
| **Modification en ligne lors de la création** | Seules les modifications de texte de base sont disponibles en ligne lorsque vous [créez et personnalisez un e-mail à partir d’un modèle](#create-personalize-from-template). Les modifications avancées nécessitent [l&#39;espace de conception visuelle](../content/email-authoring.md). |
| **Point de départ requis** | La personnalisation d’un e-mail nécessite un modèle ou un brouillon d’e-mail existant dans un programme. |
