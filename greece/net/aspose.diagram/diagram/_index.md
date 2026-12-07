---
title: "Διάγραμμα κλάσης"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "Aspose.Diagram.Diagram κλάση. Κύριο στοιχείο της ιεραρχίας αντικειμένων Visio."
type: docs
url: /el/net/aspose.diagram/diagram/
---
## Diagram class

Κύριο στοιχείο της ιεραρχίας αντικειμένων Visio.

```csharp
public class Diagram : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Diagram](diagram/#constructor)() | Ο προεπιλεγμένος κατασκευαστής. |
| [Diagram](diagram/#constructor_1)(Stream) | Δημόσιος κατασκευαστής κλάσης, φορτώνει το διάγραμμα από τη ροή. |
| [Diagram](diagram/#constructor_4)(string) | Δημόσιος κατασκευαστής κλάσης, φορτώνει το διάγραμμα από το αρχείο. |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | Δημόσιος κατασκευαστής κλάσης, φορτώνει το διάγραμμα από τη ροή χρησιμοποιώντας προεπιλεγμένη μορφή. |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | Δημόσιος κατασκευαστής κλάσης, φορτώνει το διάγραμμα από τη ροή χρησιμοποιώντας προεπιλεγμένες επιλογές φόρτωσης αρχείου. |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | Δημόσιος κατασκευαστής κλάσης, φορτώνει το διάγραμμα από το αρχείο χρησιμοποιώντας προεπιλεγμένη μορφή. |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | Δημόσιος κατασκευαστής κλάσης, φορτώνει το διάγραμμα από το αρχείο χρησιμοποιώντας προεπιλεγμένες επιλογές φόρτωσης αρχείου. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | Καθορίζει τη ενεργή σελίδα |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | Ο αριθμός έκδοσης της παρουσίας Visio που χρησιμοποιήθηκε για τη δημιουργία του εγγράφου. |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | Περιέχει τον πίνακα χρωμάτων του εγγράφου. Κάθε έγγραφο περιέχει έναν μοναδικό πίνακα χρωμάτων, ο οποίος παραθέτει τα 24 τυπικά χρώματα που είναι διαθέσιμα για εφαρμογή σε αντικείμενα όπως σχήματα, κείμενο και στρώματα στο έγγραφο. |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | Περιέχει τα στοιχεία DataConnection για το έγγραφο. |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | Η συλλογή των αντικειμένων DataRecordset που σχετίζονται με ένα αντικείμενο Document. |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | Το μοναδικό αναγνωριστικό της γλώσσας διεπαφής χρήστη που έχει καθορίσει ο χρήστης στις Προτιμήσεις γλώσσας του Microsoft Office 2010. |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | Περιέχει στοιχεία ιδιοτήτων εγγράφου όπως ο τίτλος του εγγράφου, ο συγγραφέας κ.λπ. |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | Περιέχει στοιχεία που καθορίζουν τις ρυθμίσεις του εγγράφου. |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | Καθορίζει τη δομή ShapeSheet ενός εγγράφου. |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | Περιέχει ένα κωδικοποιημένο MIME (Multipurpose Internet Mail Extensions) MAPI έντυπο δρομολόγησης email για το έγγραφο. |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | Περιέχει ένα στοιχείο EventItem για κάθε γεγονός στο οποίο πρέπει να ανταποκριθεί ένα αντικείμενο. |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | Δείχνει τη διαδρομή του φακέλου Fonts |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | Περιέχει μια συλλογή στοιχείων Font |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | Περιέχει στοιχεία για την κεφαλίδα και το υποσέλιδο ενός εγγράφου. |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | Λαμβάνει και ορίζει τον παρακολουθητή διακοπής. |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | Δείχνει αν το έγγραφο έχει τροποποιηθεί εκτός του Visio. Εάν υπάρχει, το Visio θα ελέγξει πλήρως το περιεχόμενο του αρχείου. Παραλείψτε για αρχεία που δημιουργείτε εκτός του Visio. |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | Συλλογή αντικειμένων Master. |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | Καθορίζει αν θα χρησιμοποιηθούν μετρικές μονάδες στο σχέδιο. Ορίστε αυτό το χαρακτηριστικό σε True (1) για χρήση μετρικών μονάδων· ορίστε το σε False (0) για χρήση αγγλικών μονάδων. |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | Συλλογή αντικειμένων Page. |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | Η συμβολοσειρά Ribbon XML που περνάται στο έγγραφο για την προσαρμογή της διεπαφής χρήστη του ribbon. |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | Τιμή XML. |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | Δείχνει αν το έγγραφο έχει τροποποιηθεί εκτός του Visio. Εάν υπάρχει, το Visio θα ελέγξει πλήρως το περιεχόμενο του αρχείου. Παραλείψτε για αρχεία που δημιουργείτε εκτός του Visio. |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | Συλλογή αντικειμένων StyleSheet. |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | Η συμβολοσειρά Ribbon XML που περνάει στο έγγραφο για να προσαρμόσει τη γραμμή γρήγορης πρόσβασης ή τη ribbon. |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | Αποθηκεύει πληροφορίες σχετικά με την επικύρωση διαγράμματος για το έγγραφο. |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | Λαμβάνει το VbaProject[`VbaProject`](./vbaproject/). |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | Περιέχει τα δεδομένα του έργου Microsoft Visual Basic for Applications σε κωδικοποιημένη μορφή MIME (Multipurpose Internet Mail Extensions). |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Ο αριθμός έκδοσης της παρουσίας Visio. Microsoft Visio 2010 = 14. |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | Περιέχει τα στοιχεία Window για ένα έγγραφο. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | Προσθέτει master στο διάγραμμα από το πηγαίο διάγραμμα με βάση το Name ή NameU του master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | Προσθέτει master στο διάγραμμα από ροή προτύπου με βάση το ID του master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | Προσθέτει master στο διάγραμμα από ροή προτύπου με βάση το Name ή NameU του master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | Προσθέτει master στο διάγραμμα από αρχείο προτύπου με βάση το ID του master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | Προσθέτει master στο διάγραμμα από αρχείο προτύπου με βάση το Name ή NameU του master. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | Προσθέτει σχήμα που δημιουργήθηκε από το master σε συγκεκριμένη σελίδα. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX και PinY. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | Προσθέτει σχήμα που δημιουργήθηκε από το master στη σελίδα με καθορισμένα PinX, PinY, Width και Height. |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | Συνδυάζει ένα άλλο αντικείμενο Diagram. |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | Αντιγράφει το Theme από ένα πηγαίο Diagram. |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | Εκτελεί εργασίες που ορίζονται από την εφαρμογή και σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | Λάβε τη διαδρομή φακέλου προεπιλεγμένων γραμματοσειρών |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | Λάβε τα αχρησιμοποίητα Styles |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | Δείχνει αν αυτό το διάγραμμα έχει κρυμμένες πληροφορίες. |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | Διατάσσει τα σχήματα και/ή επαναδρομολογεί τους συνδέσμους για όλες τις σελίδες του διαγράμματος. |
| [Print](../../aspose.diagram/diagram/print/#print)() | Εκτυπώνει ολόκληρο το έγγραφο στον προεπιλεγμένο εκτυπωτή. |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | Εκτυπώνει ολόκληρο το έγγραφο στον προεπιλεγμένο εκτυπωτή. |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | Εκτυπώνει ολόκληρο το έγγραφο στον καθορισμένο εκτυπωτή, χρησιμοποιώντας τον τυπικό (χωρίς διεπαφή χρήστη) ελεγκτή εκτύπωσης. |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | Εκτυπώνει το έγγραφο σύμφωνα με τις καθορισμένες ρυθμίσεις εκτυπωτή, χρησιμοποιώντας τον τυπικό (χωρίς διεπαφή χρήστη) ελεγκτή εκτύπωσης και ένα όνομα εγγράφου. |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | Εκτυπώνει ολόκληρο το έγγραφο στον καθορισμένο εκτυπωτή, χρησιμοποιώντας τον τυπικό (χωρίς διεπαφή χρήστη) ελεγκτή εκτύπωσης. |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | Εκτυπώνει το έγγραφο, χρησιμοποιώντας τον τυπικό (χωρίς διεπαφή χρήστη) ελεγκτή εκτύπωσης και ένα όνομα εγγράφου. |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | Εκτυπώνει το έγγραφο σύμφωνα με τις καθορισμένες ρυθμίσεις εκτυπωτή, χρησιμοποιώντας τον τυπικό (χωρίς διεπαφή χρήστη) ελεγκτή εκτύπωσης και ένα όνομα εγγράφου. |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | Εκτυπώνει το έγγραφο, χρησιμοποιώντας τον τυπικό (χωρίς διεπαφή χρήστη) ελεγκτή εκτύπωσης και ένα όνομα εγγράφου. |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Καλεί τη μέθοδο Refresh για όλα τα DataRecordSet στο Diagram. |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | Αφαίρεση αχρησιμοποίητων πληροφοριών |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | Αφαιρεί VBA/macro από αυτό το διάγραμμα. |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | Αποθηκεύει τα δεδομένα του διαγράμματος στη ροή. |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | Αποθηκεύει το διάγραμμα σε μια ροή χρησιμοποιώντας τις καθορισμένες επιλογές αποθήκευσης. |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | Αποθηκεύει τα δεδομένα του διαγράμματος στο αρχείο. |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | Αποθηκεύει το έγγραφο σε ένα αρχείο χρησιμοποιώντας τις καθορισμένες επιλογές αποθήκευσης. |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | Εξάγει το διάγραμμα από ροή vsd σε μορφή ροής vdw. Δεν έχει ακόμη υλοποιηθεί. |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | Εξάγει το διάγραμμα από ροή vsd σε μορφή αρχείου *.vdw. Δεν έχει ακόμη υλοποιηθεί. |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | Εξάγει το διάγραμμα από αρχείο vsd σε μορφή ροής vdw. Δεν έχει ακόμη υλοποιηθεί. |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | Εξάγει το διάγραμμα από vsd σε μορφή vdw. Δεν έχει ακόμη υλοποιηθεί. |

### Δείτε επίσης

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


