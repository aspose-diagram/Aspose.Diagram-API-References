---
title: "License.License"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "License-konstruktorn. Initierar en ny instans av denna klass"
type: docs
url: /sv/net/aspose.diagram/license/license/
---
## License constructor

Initierar en ny instans av denna klass.

```csharp
public License()
```

## Exempel

I det här exemplet kommer ett försök att hitta en licensfil med namnet MyLicense.lic i mappen som innehåller komponenten, i mappen som innehåller den anropande assemblyn, i mappen för entry‑assemblyn och sedan i de inbäddade resurserna för den anropande assemblyn.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

komponentens jar-fil:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Se även

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)


