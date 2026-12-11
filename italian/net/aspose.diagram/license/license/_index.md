---
title: "License.License"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Costruttore License. Inizializza una nuova istanza di questa classe"
type: docs
url: /it/net/aspose.diagram/license/license/
---
## License constructor

Inizializza una nuova istanza di questa classe.

```csharp
public License()
```

## Esempi

In questo esempio, si cercherà di trovare un file di licenza denominato MyLicense.lic nella cartella che contiene il componente, nella cartella che contiene l'assembly chiamante, nella cartella dell'assembly di ingresso e poi nelle risorse incorporate dell'assembly chiamante.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

il file jar del componente:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Vedi anche

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)


