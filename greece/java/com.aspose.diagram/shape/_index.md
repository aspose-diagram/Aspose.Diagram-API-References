---
title: "Σχήμα"
second_title: "Aspose.Diagram για Java API Reference"
description: "Περιέχει στοιχεία που ορίζουν ένα σχήμα σε μια κύρια σελίδα ή σε στοιχείο ομαδικού σχήματος."
type: docs
weight: 378
url: /el/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

Περιέχει στοιχεία που ορίζουν ένα σχήμα σε στοιχείο Master, Page ή ομάδας.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [Shape()](#Shape--) | Κατασκευαστής. |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [bringForward()](#bringForward--) | Μετακινεί το σχήμα μία θέση μπροστά στη σειρά z. |
| [bringToFront()](#bringToFront--) | Μετακινεί το σχήμα στο μπροστινό μέρος της σειράς z. |
| [centerDrawing()](#centerDrawing--) | Κεντράρει το σχήμα σε σχέση με την έκταση της σελίδας |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | Επιστρέφει έναν πίνακα που περιέχει τα αναγνωριστικά (IDs) των σχημάτων που είναι συνδεδεμένα με το σχήμα. |
| [convertToGroup()](#convertToGroup--) | Μετατρέπει μια επιλογή ή ένα αντικείμενο από άλλη εφαρμογή (συνδεδεμένο ή ενσωματωμένο αντικείμενο) σε ομάδα. |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | Επιστρέφει έναν πίνακα που περιέχει τα αναγνωριστικά των σχημάτων που εξαρτώνται από ένα σχήμα. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | Αποκτά τον έλεγχο ActiveX. |
| [getActs()](#getActs--) | Περιέχει μια συλλογή από στοιχεία Act. |
| [getAlign()](#getAlign--) | Δείχνει την ευθυγράμμιση ενός σχήματος σε σχέση με τον οδηγό ή το σημείο οδηγού στο οποίο το σχήμα είναι κολλημένο. |
| [getChars()](#getChars--) | Περιέχει μια συλλογή στοιχείων Char. |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | Περιέχει την τιμή συμβολοσειράς Clipping Path. |
| [getConnectionABCDs()](#getConnectionABCDs--) | Περιέχει μια συλλογή στοιχείων ConnectionABCD. |
| [getConnections()](#getConnections--) | Περιέχει μια συλλογή στοιχείων Connection. |
| [getConnectorRule()](#getConnectorRule--) | Επιστρέφει ένα connectorRule που περιέχει το αναγνωριστικό σχήματος και τη σύνδεση που είναι συνδεδεμένα με το σχήμα. |
| [getConnectorsType()](#getConnectorsType--) | Απόκτηση τύπου Connectors |
| [getContainerProperties()](#getContainerProperties--) | Περιέχει τις ContainerProperties του σχήματος. |
| [getControlData()](#getControlData--) | Αποκτά τα δεδομένα του ελέγχου. |
| [getControls()](#getControls--) | Περιέχει μια συλλογή στοιχείων Control. |
| [getData1()](#getData1--) | Περιέχει μια αυθαίρετη τιμή συμβολοσειράς που χρησιμοποιείται για την παροχή πρόσθετων πληροφοριών σχετικά με ένα σχήμα. |
| [getData2()](#getData2--) | Περιέχει μια αυθαίρετη τιμή συμβολοσειράς που χρησιμοποιείται για την παροχή πρόσθετων πληροφοριών σχετικά με ένα σχήμα. |
| [getData3()](#getData3--) | Περιέχει μια αυθαίρετη τιμή συμβολοσειράς που χρησιμοποιείται για την παροχή πρόσθετων πληροφοριών σχετικά με ένα σχήμα. |
| [getDel()](#getDel--) | Μια σημαία που υποδεικνύει εάν το στοιχείο έχει διαγραφεί τοπικά. |
| [getDiagram()](#getDiagram--) | Κύριο στοιχείο της ιεραρχίας αντικειμένων Visio. |
| [getDisplayText()](#getDisplayText--) | Απόκτηση του κειμένου που εμφανίζεται στη διεπαφή |
| [getEvent()](#getEvent--) | Περιέχει στοιχεία που καθορίζουν τύπους που ελέγχουν τα συμβάντα σχήματος. |
| [getFields()](#getFields--) | Περιέχει μια συλλογή στοιχείων Field. |
| [getFill()](#getFill--) | Περιέχει τις τρέχουσες τιμές μορφοποίησης γεμίσματος για το σχήμα και τη σκιά του σχήματος, συμπεριλαμβανομένου του μοτίβου, του χρώματος προσκηνίου και του χρώματος φόντου. |
| [getFillStyle()](#getFillStyle--) | Το StyleSheet από το οποίο αυτό το σχήμα κληρονομεί τη μορφοποίηση γεμίσματος. |
| [getForeign()](#getForeign--) | Περιέχει στοιχεία που καθορίζουν το πλάτος και το ύψος ενός αντικειμένου από άλλο πρόγραμμα που χρησιμοποιείται σε έγγραφο Microsoft Visio. |
| [getForeignData()](#getForeignData--) | Περιέχει ένα κωδικοποιημένο MIME (Multipurpose Internet Mail Extensions) BLOB δεδομένων εικόνας, όπως Windows μετααρχείο, bitmap ή δεδομένα OLE. |
| [getGeoms()](#getGeoms--) | Περιέχει μια συλλογή στοιχείων Geom. |
| [getGroup()](#getGroup--) | Περιέχει στοιχεία που ελέγχουν πώς προσθέτετε σχήματα σε μια ομάδα, μετακινείτε μέλη μιας ομάδας και επιλέγετε ομάδες. |
| [getHelp()](#getHelp--) | Περιέχει στοιχεία που καθορίζουν το θέμα του αρχείου βοήθειας του στοιχείου Shape και τις πληροφορίες πνευματικών δικαιωμάτων. |
| [getHyperlinks()](#getHyperlinks--) | Περιέχει μια συλλογή στοιχείων Hyperlink. |
| [getID()](#getID--) | Το μοναδικό ID του στοιχείου μέσα στο γονικό του στοιχείο. |
| [getImage()](#getImage--) | Περιέχει τις τιμές γάμμα, φωτεινότητας, αντίθεσης, θολώματος, όξυνσης, αποθορυβισμού και διαφάνειας για ένα bitmap. |
| [getInheritActs()](#getInheritActs--) | Περιέχει τις ενέργειες για το σχήμα που κληρονομούνται από το κύριο σχήμα. |
| [getInheritChars()](#getInheritChars--) | Περιέχει τις τιμές χαρακτήρων για το σχήμα που κληρονομούνται από το κύριο σχήμα. |
| [getInheritConnections()](#getInheritConnections--) | Περιέχει τις συνδέσεις για το σχήμα που κληρονομούνται από το κύριο σχήμα. |
| [getInheritControls()](#getInheritControls--) | Περιέχει τα στοιχεία ελέγχου για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritEvent()](#getInheritEvent--) | Περιέχει το συμβάν για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritFields()](#getInheritFields--) | Περιέχει τα πεδία για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritFill()](#getInheritFill--) | Περιέχει τις τιμές μορφοποίησης γεμίσματος για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα. |
| [getInheritGeoms()](#getInheritGeoms--) | Περιέχει τις τιμές Geoms για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | Περιέχει τη βοήθεια για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | Περιέχει τους υπερσυνδέσμους για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritLayerMem()](#getInheritLayerMem--) | Περιέχει το LayerMem για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritLayout()](#getInheritLayout--) | Περιέχει τη διάταξη για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritLine()](#getInheritLine--) | Περιέχει τις τιμές μορφοποίησης γραμμής για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα. |
| [getInheritMisc()](#getInheritMisc--) | Περιέχει το Misc για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritParas()](#getInheritParas--) | Περιέχει τα paras για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα. |
| [getInheritProps()](#getInheritProps--) | Περιέχει τα props για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritProtection()](#getInheritProtection--) | Περιέχει την προστασία για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritScratchs()](#getInheritScratchs--) | Περιέχει τα scratchs για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritTabs()](#getInheritTabs--) | Περιέχει τα tabs για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα. |
| [getInheritTextBlock()](#getInheritTextBlock--) | Περιέχει τις τιμές textblock για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα. |
| [getInheritTextXForm()](#getInheritTextXForm--) | Περιέχει τις τιμές textxform για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα. |
| [getInheritUsers()](#getInheritUsers--) | Περιέχει τους χρήστες για το σχήμα που κληρονομείται από το κύριο σχήμα. |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | Περιέχει το στοιχείο LayerMember, το οποίο καθορίζει κάθε στρώση στην οποία έχει ανατεθεί το σχήμα. |
| [getLayout()](#getLayout--) | Περιέχει στοιχεία που ελέγχουν τη θέση του σχήματος και τις ρυθμίσεις δρομολόγησης συνδέσμων. |
| [getLine()](#getLine--) | Περιέχει στοιχεία που ελέγχουν τις ιδιότητες γραμμής για ένα σχήμα, όπως το μοτίβο, το βάρος και το χρώμα. |
| [getLineStyle()](#getLineStyle--) | Φύλλο στυλ από το οποίο αυτό το σχήμα κληρονομεί τη μορφοποίηση γραμμής |
| [getMaster()](#getMaster--) | Το Master από το οποίο το σχήμα κληρονομεί τα δεδομένα του. |
| [getMasterShape()](#getMasterShape--) | Αυτό το χαρακτηριστικό μπορεί να υπάρχει μόνο σε σχήματα που είναι μέλη ενός ομαδικού σχήματος, και η ομάδα είναι μια παρουσία ενός master. |
| [getMisc()](#getMisc--) | Περιέχει στοιχεία που καθορίζουν το θέμα του αρχείου βοήθειας του στοιχείου Shape και τις πληροφορίες πνευματικών δικαιωμάτων. |
| [getName()](#getName--) | Το όνομα του στοιχείου. |
| [getNameU()](#getNameU--) | Το καθολικό όνομα του στοιχείου. |
| [getOneD()](#getOneD--) | Καθορίζει εάν το σχήμα συμπεριφέρεται ως αντικείμενο μονοδιάστατο (1‑Δ). |
| [getPage()](#getPage--) | Κύριο στοιχείο της ιεραρχίας αντικειμένων Visio. |
| [getParas()](#getParas--) | Περιέχει μια συλλογή στοιχείων Para. |
| [getParentShape()](#getParentShape--) | Γονέας του σχήματος. |
| [getProps()](#getProps--) | Περιέχει μια συλλογή στοιχείων Prop. |
| [getProtection()](#getProtection--) | Το κλείδωμα βοηθά στην αποτροπή ακούσιων αλλαγών στο σχήμα, αλλά δεν εμποδίζει το Microsoft Visio από το να επαναφέρει τιμές σε άλλες περιστάσεις. |
| [getPureText()](#getPureText--) | Λάβετε τη συμβολοσειρά κειμένου |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | Επιστρέφει το RelationFlag που αντιπροσωπεύει τη σχέση ενός σχήματος με ένα άλλο σχήμα. |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | Επιστρέφει το RelationShapeCollection που αντιπροσωπεύει τα relationshapes ενός σχήματος. |
| [getRootShape()](#getRootShape--) | Επιστρέφει το κορυφαίο σχήμα μιας παρουσίας εάν αυτό το σχήμα είναι μέρος μιας κύριας παρουσίας. |
| [getScratchs()](#getScratchs--) | Περιέχει μια συλλογή στοιχείων Scratch. |
| [getShapes()](#getShapes--) | Περιέχει μια συλλογή από στοιχεία Shape. |
| [getSmartTagDefs()](#getSmartTagDefs--) | Περιέχει μια συλλογή από στοιχεία SmartTagDef. |
| [getTabsCollection()](#getTabsCollection--) | Περιέχει μια συλλογή στοιχείων Tab. |
| [getText()](#getText--) | Περιέχει το κείμενο ενός σχήματος. |
| [getTextBlock()](#getTextBlock--) | Περιέχει στοιχεία που καθορίζουν την ευθυγράμμιση, τα περιθώρια και τις προεπιλεγμένες θέσεις διακοπής καρτέλας του κειμένου σε ένα μπλοκ κειμένου σχήματος. |
| [getTextStyle()](#getTextStyle--) | StyleSheet από το οποίο αυτό το σχήμα κληρονομεί τη μορφοποίηση κειμένου. |
| [getTextXForm()](#getTextXForm--) | Περιέχει στοιχεία που καθορίζουν πληροφορίες τοποθέτησης για το μπλοκ κειμένου ενός σχήματος. |
| [getThreeDFormat()](#getThreeDFormat--) | Λαμβάνει το ThreeDFormat. |
| [getTwoD()](#getTwoD--) | Καθορίζει εάν το σχήμα συμπεριφέρεται ως δισδιάστατο (2‑Δ) αντικείμενο. |
| [getType()](#getType--) | Ο τύπος ενός σχήματος. |
| [getUniqueID()](#getUniqueID--) | Ένα GUID (παγκοσμίως μοναδικό αναγνωριστικό) που έχει εκχωρηθεί στο σχήμα. |
| [getUsers()](#getUsers--) | Περιέχει μια συλλογή στοιχείων User. |
| [getXForm()](#getXForm--) | Περιέχει στοιχεία που καθορίζουν γενικές πληροφορίες τοποθέτησης για ένα σχήμα. |
| [getXForm1D()](#getXForm1D--) | Περιέχει τις συντεταγμένες x και y του αρχικού και του τελικού σημείου ενός 1‑Δ σχήματος. |
| [getZOrderIndex()](#getZOrderIndex--) | Επιστρέφει το δείκτη ενός σχήματος στη σειρά z, εκτός του οδηγού σχήματος. |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | Επιστρέφει έναν πίνακα που περιέχει τα αναγνωριστικά των σχημάτων που είναι κολλημένα σε ένα σχήμα. |
| [hasThemeColor()](#hasThemeColor--) | Λαμβάνει εάν το σχήμα έχει χρώμα θέματος. |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | Δείχνει εάν αυτά τα δύο σχήματα είναι συνδεδεμένα. |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | Δείχνει εάν αυτό το σχήμα περιέχει άλλο σχήμα. |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | Δείχνει εάν αυτά τα δύο σχήματα είναι κολλημένα. |
| [isInGroup()](#isInGroup--) | Δείχνει εάν αυτό το σχήμα βρίσκεται σε ομαδικό σχήμα. |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | Δείχνει εάν αυτό το σχήμα τέμνει άλλο σχήμα. |
| [move(double dX, double dY)](#move-double-double-) | Μετακινεί το σχήμα κατά dX και dY ίντσες από την τρέχουσα θέση. |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | Μετακινεί το σχήμα σε νέα απόλυτη θέση στη σελίδα. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | Ανανεώνει τη θέση του σχήματος, συμπεριλαμβανομένων των xform, connection και geom, όταν αλλάζει το κείμενο του σχήματος ή άλλων. |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | Αντικαθιστά τη συμβολοσειρά κειμένου ενός σχήματος. |
| [sendBackward()](#sendBackward--) | Μετακινεί το σχήμα πίσω κατά μία θέση στη σειρά z. |
| [sendToBack()](#sendToBack--) | Μετακινεί το σχήμα στο τέλος της σειράς z. |
| [setAngle(double angle)](#setAngle-double-) | Ορίζει τη νέα γωνία του σχήματος. |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλούμε δείτε [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | Ορίστε την τιμή κώδικα Jump και την τιμή στυλ Jump για το Connector |
| [setConnectorsType(int type)](#setConnectorsType-int-) | Ορίστε τον τύπο των Connectors |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) |
| [setData1(String value)](#setData1-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getData1()](../../com.aspose.diagram/shape\#getData1--) |
| [setData2(String value)](#setData2-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getData2()](../../com.aspose.diagram/shape\#getData2--) |
| [setData3(String value)](#setData3-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getData3()](../../com.aspose.diagram/shape\#getData3--) |
| [setDel(int value)](#setDel-int-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getDel()](../../com.aspose.diagram/shape\#getDel--) |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getEvent()](../../com.aspose.diagram/shape\#getEvent--) |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) |
| [setHeight(double height)](#setHeight-double-) | Ορίζει νέο ύψος του σχήματος. |
| [setID(long value)](#setID-long-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getID()](../../com.aspose.diagram/shape\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getMaster()](../../com.aspose.diagram/shape\#getMaster--) |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) |
| [setName(String value)](#setName-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getName()](../../com.aspose.diagram/shape\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getNameU()](../../com.aspose.diagram/shape\#getNameU--) |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getPage()](../../com.aspose.diagram/shape\#getPage--) |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | Εφαρμόστε ένα προεπιλεγμένο θέμα σε αυτό το σχήμα |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | Εφαρμόστε μια προεπιλεγμένη παραλλαγή θέματος quickstyle σε αυτό το σχήμα |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | pply μια προεπιλεγμένη παραλλαγή θέματος quickstyle σε αυτό το σχήμα, όπως οι επιλογές στυλ θέματος στη λίστα επιλογών στυλ σχήματος |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | Εφαρμόστε μια προεπιλεγμένη παραλλαγή θέματος σε αυτό το σχήμα |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getProps()](../../com.aspose.diagram/shape\#getProps--) |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getText()](../../com.aspose.diagram/shape\#getText--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) |
| [setTwoD(boolean value)](#setTwoD-boolean-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) |
| [setType(int value)](#setType-int-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getType()](../../com.aspose.diagram/shape\#getType--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) |
| [setWidth(double width)](#setWidth-double-) | Ορίζει νέο πλάτος του σχήματος. |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getXForm()](../../com.aspose.diagram/shape\#getXForm--) |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | Δημιουργεί το html του σχήματος και το αποθηκεύει σε ροή με τη συγκεκριμένη μορφή. |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | Δημιουργεί το html του σχήματος και το αποθηκεύει σε ροή με τη συγκεκριμένη μορφή. |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | Δημιουργεί το html και το αποθηκεύει σε αρχείο. |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | Δημιουργεί την εικόνα του σχήματος και την αποθηκεύει σε ροή με τη συγκεκριμένη μορφή. |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | Δημιουργεί την εικόνα του σχήματος και την αποθηκεύει σε ροή με τη συγκεκριμένη μορφή. |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | Δημιουργεί την εικόνα του σχήματος και την αποθηκεύει σε αρχείο. |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | Δημιουργεί το pdf του σχήματος και το αποθηκεύει σε ροή. |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | Δημιουργεί το pdf του σχήματος και το αποθηκεύει σε ροή. |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | Αποθηκεύει το σχήμα σε αρχείο pdf. |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | Αποθηκεύει το σχήμα σε αρχείο svg. |
| [ungroup()](#ungroup--) | Απομαδοποίηση σχήματος |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


Κατασκευαστής.

### bringForward() {#bringForward--}
```
public void bringForward()
```


Μετακινεί το σχήμα μία θέση μπροστά στη σειρά z.

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


Μετακινεί το σχήμα στο μπροστινό μέρος της σειράς z.

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


Κεντράρει το σχήμα σε σχέση με την έκταση της σελίδας

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


Επιστρέφει έναν πίνακα που περιέχει τα αναγνωριστικά (IDs) των σχημάτων που είναι συνδεδεμένα με το σχήμα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημαία | int | Φιλτράρει τον πίνακα των επιστρεφόμενων IDs σχήματος με βάση τη διεύθυνση των συνδετήρων. Δείτε τις Παρατηρήσεις για πιθανές τιμές Aspose.Diagram.ConnectedShapesFlags. |
| categoryFilter | java.lang.String | Φιλτράρει τον πίνακα των επιστρεφόμενων IDs σχήματος περιορίζοντάς το στα IDs των σχημάτων που ταιριάζουν με την καθορισμένη categoryString. |

**Returns:**
long[] - IDs arraylong.
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


Μετατρέπει μια επιλογή ή ένα αντικείμενο από άλλη εφαρμογή (συνδεδεμένο ή ενσωματωμένο αντικείμενο) σε ομάδα.

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | Σχήμα προέλευσης |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


Επιστρέφει έναν πίνακα που περιέχει τα αναγνωριστικά των σχημάτων που εξαρτώνται από ένα σχήμα.

**Returns:**
long[] - IDs arraylong.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


Αποκτά τον έλεγχο ActiveX.

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


Περιέχει μια συλλογή από στοιχεία Act.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


Δείχνει τη στοίχιση ενός σχήματος σε σχέση με την οδηγία ή το σημείο οδηγίας στο οποίο το σχήμα είναι κολλημένο. Το στοιχείο Align εμφανίζεται μόνο για σχήματα που είναι κολλημένα σε οδηγίες ή σημεία οδηγίας.

**Returns:**
[Align](../../com.aspose.diagram/align)
### getChars() {#getChars--}
```
public CharCollection getChars()
```


Περιέχει μια συλλογή στοιχείων Char.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClippingPath() {#getClippingPath--}
```
public String getClippingPath()
```


Περιέχει την τιμή συμβολοσειράς Clipping Path.

**Returns:**
java.lang.String
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


Περιέχει μια συλλογή στοιχείων ConnectionABCD.

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Περιέχει μια συλλογή στοιχείων Connection.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


Επιστρέφει ένα connectorRule που περιέχει το αναγνωριστικό σχήματος και τη σύνδεση που είναι συνδεδεμένα με το σχήμα.

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


Απόκτηση τύπου Connectors

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


Περιέχει τις ContainerProperties του σχήματος.

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


Αποκτά τα δεδομένα του ελέγχου.

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


Περιέχει μια συλλογή στοιχείων Control.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


Περιέχει μια αυθαίρετη τιμή συμβολοσειράς που χρησιμοποιείται για την παροχή πρόσθετων πληροφοριών σχετικά με ένα σχήμα.

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


Περιέχει μια αυθαίρετη τιμή συμβολοσειράς που χρησιμοποιείται για την παροχή πρόσθετων πληροφοριών σχετικά με ένα σχήμα.

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


Περιέχει μια αυθαίρετη τιμή συμβολοσειράς που χρησιμοποιείται για την παροχή πρόσθετων πληροφοριών σχετικά με ένα σχήμα.

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


Σημαία που υποδεικνύει εάν το στοιχείο έχει διαγραφεί τοπικά. Μια τιμή 1 υποδεικνύει ότι το στοιχείο έχει διαγραφεί τοπικά.

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


Κύριο στοιχείο της ιεραρχίας αντικειμένων Visio.

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


Απόκτηση του κειμένου που εμφανίζεται στη διεπαφή

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


Περιέχει στοιχεία που καθορίζουν τύπους που ελέγχουν τα συμβάντα σχήματος.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


Περιέχει μια συλλογή στοιχείων Field.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getFill() {#getFill--}
```
public Fill getFill()
```


Περιέχει τις τρέχουσες τιμές μορφοποίησης γεμίσματος για το σχήμα και τη σκιά του σχήματος, συμπεριλαμβανομένου του μοτίβου, του χρώματος προσκηνίου και του χρώματος φόντου.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


Το StyleSheet από το οποίο αυτό το σχήμα κληρονομεί τη μορφοποίηση γεμίσματος.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Περιέχει στοιχεία που καθορίζουν το πλάτος και το ύψος ενός αντικειμένου από άλλο πρόγραμμα που χρησιμοποιείται σε έγγραφο Microsoft Visio. Περιλαμβάνει επίσης στοιχεία που καθορίζουν την απόσταση με την οποία η εικόνα του αντικειμένου είναι μετατοπισμένη εντός των ορίων του.

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Περιέχει ένα κωδικοποιημένο MIME (Multipurpose Internet Mail Extensions) BLOB δεδομένων εικόνας, όπως Windows μετααρχείο, bitmap ή δεδομένα OLE.

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


Περιέχει μια συλλογή στοιχείων Geom.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


Περιέχει στοιχεία που ελέγχουν πώς προσθέτετε σχήματα σε μια ομάδα, μετακινείτε μέλη μιας ομάδας και επιλέγετε ομάδες.

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


Περιέχει στοιχεία που καθορίζουν το θέμα του αρχείου βοήθειας του στοιχείου Shape και τις πληροφορίες πνευματικών δικαιωμάτων.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Περιέχει μια συλλογή στοιχείων Hyperlink.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


Το μοναδικό ID του στοιχείου μέσα στο γονικό του στοιχείο.

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


Περιέχει τις τιμές γάμμα, φωτεινότητας, αντίθεσης, θολώματος, όξυνσης, αποθορυβισμού και διαφάνειας για ένα bitmap.

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


Περιέχει τις ενέργειες για το σχήμα που κληρονομούνται από το κύριο σχήμα.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


Περιέχει τις τιμές χαρακτήρων για το σχήμα που κληρονομούνται από το κύριο σχήμα.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


Περιέχει τις συνδέσεις για το σχήμα που κληρονομούνται από το κύριο σχήμα.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


Περιέχει τα στοιχεία ελέγχου για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


Περιέχει το συμβάν για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


Περιέχει τα πεδία για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


Περιέχει τις τιμές μορφοποίησης γεμίσματος για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


Περιέχει τις τιμές Geoms για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getInheritGroup() {#getInheritGroup--}
```
public Group getInheritGroup()
```




**Returns:**
[Group](../../com.aspose.diagram/group)
### getInheritHelp() {#getInheritHelp--}
```
public Help getInheritHelp()
```


Περιέχει τη βοήθεια για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


Περιέχει τους υπερσυνδέσμους για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


Περιέχει το LayerMem για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


Περιέχει τη διάταξη για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


Περιέχει τις τιμές μορφοποίησης γραμμής για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα.

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


Περιέχει το Misc για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


Περιέχει τα paras για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


Περιέχει τα props για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


Περιέχει την προστασία για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


Περιέχει τα scratchs για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


Περιέχει τα tabs για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


Περιέχει τις τιμές textblock για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


Περιέχει τις τιμές textxform για το σχήμα που κληρονομείται από το γονικό στυλ και το κύριο σχήμα.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


Περιέχει τους χρήστες για το σχήμα που κληρονομείται από το κύριο σχήμα.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getInheritXForm() {#getInheritXForm--}
```
public XForm getInheritXForm()
```




**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getInheritXForm1D() {#getInheritXForm1D--}
```
public XForm1D getInheritXForm1D()
```




**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getLayerMem() {#getLayerMem--}
```
public LayerMem getLayerMem()
```


Περιέχει το στοιχείο LayerMember, το οποίο καθορίζει κάθε στρώση στην οποία έχει ανατεθεί το σχήμα.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


Περιέχει στοιχεία που ελέγχουν τη θέση του σχήματος και τις ρυθμίσεις δρομολόγησης συνδέσμων.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


Περιέχει στοιχεία που ελέγχουν τις ιδιότητες της γραμμής για ένα σχήμα, όπως το μοτίβο, το βάρος και το χρώμα. Αυτά τα στοιχεία καθορίζουν εάν τα άκρα της γραμμής είναι μορφοποιημένα (για παράδειγμα, με κεφαλή βέλους), το μέγεθος των μορφών άκρων γραμμής, την ακτίνα του στρογγυλοποιημένου κύκλου που εφαρμόζεται στη γραμμή και το στυλ άκρου γραμμής (στρογγυλό ή τετράγωνο).

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


Φύλλο στυλ από το οποίο αυτό το σχήμα κληρονομεί τη μορφοποίηση γραμμής

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


Το Master από το οποίο το σχήμα κληρονομεί τα δεδομένα του.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


Αυτό το χαρακτηριστικό μπορεί να υπάρχει μόνο σε σχήματα που είναι μέλη ενός ομαδικού σχήματος, και η ομάδα είναι ένα αντίτυπο ενός master. Το χαρακτηριστικό περιέχει ένα ID που αναφέρεται στο αντίστοιχο υπο‑σχήμα στο master.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


Περιέχει στοιχεία που καθορίζουν το θέμα του αρχείου βοήθειας του στοιχείου Shape και τις πληροφορίες πνευματικών δικαιωμάτων.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getName() {#getName--}
```
public String getName()
```


Το όνομα του στοιχείου.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


Το καθολικό όνομα του στοιχείου.

**Returns:**
java.lang.String
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


Καθορίζει εάν το σχήμα συμπεριφέρεται ως αντικείμενο μονοδιάστατο (1‑Δ). Μόνο για ανάγνωση.

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


Κύριο στοιχείο της ιεραρχίας αντικειμένων Visio.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Περιέχει μια συλλογή στοιχείων Para.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


Γονέας του σχήματος.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Περιέχει μια συλλογή στοιχείων Prop.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


Το κλείδωμα βοηθά στην αποφυγή ακούσιων αλλαγών στο σχήμα, αλλά δεν εμποδίζει το Microsoft Visio από το να επαναφέρει τιμές σε άλλες περιπτώσεις. Επίσης, δεν προστατεύει από αλλαγές που γίνονται στο παράθυρο ShapeSheet.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


Λάβετε τη συμβολοσειρά κειμένου

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


Επιστρέφει το RelationFlag που αντιπροσωπεύει τη σχέση ενός σχήματος με ένα άλλο σχήμα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | Σχήμα |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


Επιστρέφει το RelationShapeCollection που αντιπροσωπεύει τα relationshapes ενός σχήματος.

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


Επιστρέφει το σχήμα ανώτερου επιπέδου μιας εμφάνισης εάν αυτό το σχήμα είναι μέρος μιας εμφάνισης master. Μόνο για ανάγνωση.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Περιέχει μια συλλογή στοιχείων Scratch.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Περιέχει μια συλλογή από στοιχεία Shape.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


Περιέχει μια συλλογή από στοιχεία SmartTagDef.

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Περιέχει μια συλλογή στοιχείων Tab.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


Περιέχει το κείμενο ενός σχήματος.

**Returns:**
[Text](../../com.aspose.diagram/text)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


Περιέχει στοιχεία που καθορίζουν την ευθυγράμμιση, τα περιθώρια και τις προεπιλεγμένες θέσεις διακοπής καρτέλας του κειμένου σε ένα μπλοκ κειμένου σχήματος.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


StyleSheet από το οποίο αυτό το σχήμα κληρονομεί τη μορφοποίηση κειμένου.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


Περιέχει στοιχεία που καθορίζουν πληροφορίες τοποθέτησης για το μπλοκ κειμένου ενός σχήματος.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


Λαμβάνει το ThreeDFormat.

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


Καθορίζει εάν το σχήμα συμπεριφέρεται ως δισδιάστατο (2‑Δ) αντικείμενο.

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


Ο τύπος ενός σχήματος. Μπορεί να είναι μία από τις ακόλουθες τιμές: Group, Shape, Guide ή Foreign.

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


Ένα GUID (παγκοσμίως μοναδικό αναγνωριστικό) που έχει εκχωρηθεί στο σχήμα.

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


Περιέχει μια συλλογή στοιχείων User.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


Περιέχει στοιχεία που καθορίζουν γενικές πληροφορίες τοποθέτησης για ένα σχήμα.

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


Περιέχει τις συντεταγμένες x και y του αρχικού και του τελικού σημείου ενός σχήματος 1‑Δ. Αυτό το στοιχείο εμφανίζεται μόνο για σχήματα 1‑Δ.

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


Επιστρέφει το δείκτη ενός σχήματος στη σειρά z, εκτός του οδηγού σχήματος.

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


Επιστρέφει έναν πίνακα που περιέχει τα αναγνωριστικά των σχημάτων που είναι κολλημένα σε ένα σχήμα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| σημαία | int | Η διαστατικότητα και η κατεύθυνση των σημείων σύνδεσης των σχημάτων που θα επιστραφούν. Δείτε τις Παρατηρήσεις για τις πιθανές τιμές Aspose.Diagram.GluedShapesFlags. |
| categoryFilter | java.lang.String | Φιλτράρει τον πίνακα των επιστρεφόμενων IDs σχήματος περιορίζοντάς το στα IDs των σχημάτων που ταιριάζουν με την καθορισμένη categoryString. |
| otherShape | [Shape](../../com.aspose.diagram/shape) | Προαιρετικό: επιπλέον σχήμα στο οποίο πρέπει επίσης να κολλήσουν τα επιστρεφόμενα σχήματα, μπορεί να είναι [Σχήμα](../../com.aspose.diagram/shape) ή null. |

**Returns:**
long[] - IDs arraylong.
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


Λαμβάνει εάν το σχήμα έχει χρώμα θέματος.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isConnected(Shape shape) {#isConnected-com.aspose.diagram.Shape-}
```
public boolean isConnected(Shape shape)
```


Δείχνει εάν αυτά τα δύο σχήματα είναι συνδεδεμένα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | σχήμα |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


Δείχνει εάν αυτό το σχήμα περιέχει άλλο σχήμα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


Δείχνει εάν αυτά τα δύο σχήματα είναι κολλημένα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | σχήμα |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


Δείχνει εάν αυτό το σχήμα βρίσκεται σε ομαδικό σχήμα.

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


Δείχνει εάν αυτό το σχήμα τέμνει άλλο σχήμα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


Μετακινεί το σχήμα κατά dX και dY ίντσες από την τρέχουσα θέση.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| dX | double | Μετατόπιση X double. |
| dY | double | Μετατόπιση Y double. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


Μετακινεί το σχήμα σε νέα απόλυτη θέση στη σελίδα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| newPinX | double | Νέα συντεταγμένη x του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με το αρχικό σημείο του γονέα. double. |
| newPinY | double | Νέα συντεταγμένη y του ακροδέκτη του σχήματος (κέντρο περιστροφής) σε σχέση με το αρχικό σημείο του γονέα. double. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### refreshData() {#refreshData--}
```
public void refreshData()
```




### refreshData(CalculateOptions options) {#refreshData-com.aspose.diagram.CalculateOptions-}
```
public void refreshData(CalculateOptions options)
```


Ανανεώνει τη θέση του σχήματος συμπεριλαμβανομένων των xform, σύνδεσης και γεωμετρίας όταν αλλάζει το κείμενο του σχήματος ή άλλων. Θα συλλέξουμε τα δεδομένα του σχήματος όπως το κείμενο του σχήματος, στη συνέχεια θα υπολογίσουμε τη θέση του σχήματος. Αυτή η μέθοδος χρησιμοποιείται μόνο για την ανανέωση των δεδομένων του σχήματος.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


Αντικαθιστά τη συμβολοσειρά κειμένου ενός σχήματος.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| κείμενο | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


Μετακινεί το σχήμα πίσω κατά μία θέση στη σειρά z.

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


Μετακινεί το σχήμα στο τέλος της σειράς z.

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


Ορίζει τη νέα γωνία του σχήματος. Η μονάδα της γωνίας είναι το ακτίνιο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| γωνία | double | Νέα γωνία της οποίας η μονάδα είναι το ακτίνιο, όχι το βαθμό double. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλούμε δείτε [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


Ορίστε την τιμή κώδικα Jump και την τιμή στυλ Jump για το Connector

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| κώδικας | int | Τιμή Jump Code |
| στυλ | int | Στυλ Jump Code |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


Ορίστε τον τύπο των Connectors

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τύπος | int | Τιμή τύπου συνδέσμων |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getData1()](../../com.aspose.diagram/shape\#getData1--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getData2()](../../com.aspose.diagram/shape\#getData2--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getData3()](../../com.aspose.diagram/shape\#getData3--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getDel()](../../com.aspose.diagram/shape\#getDel--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getEvent()](../../com.aspose.diagram/shape\#getEvent--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


Ορίζει νέο ύψος του σχήματος.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ύψος | double | Νέο ύψος double. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getID()](../../com.aspose.diagram/shape\#getID--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getMaster()](../../com.aspose.diagram/shape\#getMaster--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getName()](../../com.aspose.diagram/shape\#getName--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getNameU()](../../com.aspose.diagram/shape\#getNameU--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getPage()](../../com.aspose.diagram/shape\#getPage--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


Εφαρμόστε ένα προεπιλεγμένο θέμα σε αυτό το σχήμα

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


Εφαρμόστε μια προεπιλεγμένη παραλλαγή θέματος quickstyle σε αυτό το σχήμα

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


pply μια προεπιλεγμένη παραλλαγή θέματος quickstyle σε αυτό το σχήμα, όπως οι επιλογές στυλ θέματος στη λίστα επιλογών στυλ σχήματος

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| styleIndex | int | η σειρά των πινάκων στυλ |
| colorIndex | int | η στήλη των πινάκων στυλ |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


Εφαρμόστε μια προεπιλεγμένη παραλλαγή θέματος σε αυτό το σχήμα

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getProps()](../../com.aspose.diagram/shape\#getProps--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getText()](../../com.aspose.diagram/shape\#getText--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getType()](../../com.aspose.diagram/shape\#getType--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


Ορίζει νέο πλάτος του σχήματος.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| πλάτος | double | Νέο widthdouble. |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getXForm()](../../com.aspose.diagram/shape\#getXForm--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


Δημιουργεί το html του σχήματος και το αποθηκεύει σε ροή με τη συγκεκριμένη μορφή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | java.io.InputStream | Η ροή εξόδου. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Πρόσθετες επιλογές δημιουργίας html |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


Δημιουργεί το html του σχήματος και το αποθηκεύει σε ροή με τη συγκεκριμένη μορφή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | java.io.OutputStream | Η ροή εξόδου. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Πρόσθετες επιλογές δημιουργίας html |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


Δημιουργεί το html και το αποθηκεύει σε αρχείο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| fileName | java.lang.String | Το όνομα αρχείου με πλήρη διαδρομή. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | επιλογές αποθήκευσης html |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


Δημιουργεί την εικόνα του σχήματος και την αποθηκεύει σε ροή με τη συγκεκριμένη μορφή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | java.io.InputStream | Η ροή εξόδου. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Πρόσθετες επιλογές δημιουργίας εικόνας |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


Δημιουργεί την εικόνα του σχήματος και την αποθηκεύει σε ροή με τη συγκεκριμένη μορφή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | java.io.OutputStream | Η ροή εξόδου. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Πρόσθετες επιλογές δημιουργίας εικόνας |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


Δημιουργεί την εικόνα σχήματος και την αποθηκεύει σε αρχείο. Η επέκταση του ονόματος αρχείου καθορίζει τη μορφή της εικόνας.

Η μορφή της εικόνας καθορίζεται με τη χρήση της επέκτασης του ονόματος αρχείου. Για παράδειγμα, εάν καθορίσετε "myfile.png", τότε η εικόνα θα αποθηκευτεί σε μορφή PNG. Οι ακόλουθες επεκτάσεις αρχείων αναγνωρίζονται: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| imageFile | java.lang.String | Το όνομα αρχείου εικόνας με πλήρη διαδρομή. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Πρόσθετες επιλογές δημιουργίας εικόνας |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


Δημιουργεί το pdf του σχήματος και το αποθηκεύει σε ροή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | java.io.InputStream | Η ροή εξόδου. |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


Δημιουργεί το pdf του σχήματος και το αποθηκεύει σε ροή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | java.io.OutputStream | Η ροή εξόδου. |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


Αποθηκεύει το σχήμα σε αρχείο pdf.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| fileName | java.lang.String | το όνομα αρχείου pdf με πλήρη διαδρομή |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toSvg(String fileName, SVGSaveOptions options) {#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-}
```
public void toSvg(String fileName, SVGSaveOptions options)
```


Αποθηκεύει το σχήμα σε αρχείο svg.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| fileName | java.lang.String | το όνομα αρχείου svg με πλήρη διαδρομή |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | Επιλογές αποθήκευσης Svg |

### ungroup() {#ungroup--}
```
public void ungroup()
```


Απομαδοποίηση σχήματος

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

