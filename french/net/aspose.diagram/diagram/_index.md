---
title: "Diagramme de classe"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.Diagram. Élément racine de la hiérarchie des objets Visio"
type: docs
url: /fr/net/aspose.diagram/diagram/
---
## Diagram class

Élément racine de la hiérarchie des objets Visio.

```csharp
public class Diagram : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Diagram](diagram/#constructor)() | Le constructeur par défaut. |
| [Diagram](diagram/#constructor_1)(Stream) | Constructeur public de classe, charge le diagramme depuis le flux. |
| [Diagram](diagram/#constructor_4)(string) | Constructeur public de classe, charge le diagramme depuis le fichier. |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | Constructeur public de classe, charge le diagramme depuis le flux en utilisant un format prédéfini. |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | Constructeur public de classe, charge le diagramme depuis le flux en utilisant des options de chargement de fichier prédéfinies. |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | Constructeur public de classe, charge le diagramme depuis le fichier en utilisant un format prédéfini. |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | Constructeur public de classe, charge le diagramme depuis le fichier en utilisant des options de chargement de fichier prédéfinies. |

## Propriétés

| Nom | Description |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | Spécifie la page active |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | Le numéro de build de l'instance Visio utilisée pour créer le document. |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | Contient la table de couleurs du document. Chaque document contient une seule table de couleurs, qui répertorie les 24 couleurs standard disponibles pour l'application aux objets tels que les formes, le texte et les calques du document. |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | Contient les éléments DataConnection du document. |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | La collection d'objets DataRecordset associés à un objet Document. |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | L'ID unique de la langue de l'interface utilisateur que l'utilisateur a spécifiée dans les Préférences de langue de Microsoft Office 2010. |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | Contient des éléments de propriétés du document tels que le titre du document, l'auteur, etc. |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | Contient des éléments qui spécifient les paramètres du document. |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | Spécifie la structure ShapeSheet d'un document. |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | Contient un bordereau d'acheminement d'e-mail MAPI encodé MIME (Multipurpose Internet Mail Extensions) pour le document. |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | Contient un élément EventItem pour chaque événement auquel un objet doit répondre. |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | Indique le chemin du dossier Fonts |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | Contient une collection d'éléments Font |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | Contient des éléments pour l'en-tête et le pied de page d'un document. |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | Obtient et définit le moniteur d'interruption. |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | Indique si le document a été modifié en dehors de Visio. Si présent, Visio testera entièrement le contenu du fichier. Omettre pour les fichiers que vous créez en dehors de Visio. |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | Collection d'objets Master. |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | Indique s'il faut utiliser des unités métriques dans le dessin. Définissez cet attribut sur True (1) pour utiliser les unités métriques ; définissez-le sur False (0) pour utiliser les unités anglaises. |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | Collection d'objets Page. |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | La chaîne XML du Ruban qui est transmise au document pour personnaliser l'interface utilisateur du ruban. |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | Valeur XML. |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | Indique si le document a été modifié en dehors de Visio. Si présent, Visio testera entièrement le contenu du fichier. Omettre pour les fichiers que vous créez en dehors de Visio. |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | Collection d'objets StyleSheet. |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | La chaîne XML du Ribbon qui est transmise au document pour personnaliser la barre d'accès rapide ou le ruban. |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | Stocke les informations sur la validation du diagramme pour le document. |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | Obtient le VbaProject[`VbaProject`](./vbaproject/). |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | Contient les données du projet Microsoft Visual Basic for Applications au format encodé MIME (Multipurpose Internet Mail Extensions). |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Le numéro de version de l'instance Visio. Microsoft Visio 2010 = 14. |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | Contient les éléments Window d'un document. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | Ajoute le master au diagramme à partir du diagramme source par le Nom ou NameU du master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | Ajoute le master au diagramme à partir du flux de modèle par l'ID du master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | Ajoute le master au diagramme à partir du flux de modèle par le Nom ou NameU du master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | Ajoute le master au diagramme à partir du fichier de modèle par l'ID du master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | Ajoute le master au diagramme à partir du fichier de modèle par le Nom ou NameU du master. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | Ajoute une forme créée par le maître à une page spécifique. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | Ajoute une forme créée par le maître sur la page avec les coordonnées PinX et PinY définies. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | Ajoute une forme créée par le maître sur la page avec les coordonnées PinX, PinY, la largeur et la hauteur définies. |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | Combine un autre objet Diagram. |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | Copie le thème d'un diagramme source. |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | Effectue les tâches définies par l'application associées à la libération, la remise ou la réinitialisation des ressources non gérées. |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | Obtenir le chemin du dossier des polices par défaut |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | Obtenir les styles inutilisés |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | Indique si ce diagramme contient des informations cachées. |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | Dispose les formes et/ou reroute les connecteurs pour toutes les pages du diagramme. |
| [Print](../../aspose.diagram/diagram/print/#print)() | Imprime le document complet sur l'imprimante par défaut. |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | Imprime le document complet sur l'imprimante par défaut. |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | Imprime le document complet sur l'imprimante spécifiée, en utilisant le contrôleur d'impression standard (sans interface utilisateur). |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | Imprime le document selon les paramètres d'imprimante spécifiés, en utilisant le contrôleur d'impression standard (sans interface utilisateur) et un nom de document. |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | Imprime le document complet sur l'imprimante spécifiée, en utilisant le contrôleur d'impression standard (sans interface utilisateur). |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | Imprime le document, en utilisant le contrôleur d'impression standard (sans interface utilisateur) et un nom de document. |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | Imprime le document selon les paramètres d'imprimante spécifiés, en utilisant le contrôleur d'impression standard (sans interface utilisateur) et un nom de document. |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | Imprime le document, en utilisant le contrôleur d'impression standard (sans interface utilisateur) et un nom de document. |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Invoque la méthode Refresh pour tous les DataRecordSet du Diagram. |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | Supprimer les informations inutilisées |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | Supprime le VBA/macro de ce diagramme. |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | Enregistre les données du diagramme dans le flux. |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | Enregistre le diagramme dans un flux en utilisant les options d'enregistrement spécifiées. |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | Enregistre les données du diagramme dans le fichier. |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | Enregistre le document dans un fichier en utilisant les options d'enregistrement spécifiées. |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | Exporte le diagramme d'un flux vsd vers le format de flux vdw. Pas encore implémenté. |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | Exporte le diagramme d'un flux vsd vers le format de fichier *.vdw. Pas encore implémenté. |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | Exporte le diagramme d'un fichier vsd vers le format de flux vdw. Pas encore implémenté. |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | Exporte le diagramme de vsd vers le format vdw. Pas encore implémenté. |

### Voir aussi

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


