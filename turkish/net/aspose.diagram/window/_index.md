---
title: "Sınıf Window"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Window sınıfı. Microsoft Visio örneğinde açık bir pencereyi temsil eder. Bu öğe, DatadiagramML dosyası Visio tarafından ilk kez açıldığında uygulama çalışma alanında bir kullanıcı arayüzü penceresini tam olarak yeniden oluşturmak için gerekli bilgileri içerir."
type: docs
url: /tr/net/aspose.diagram/window/
---
## Window class

Microsoft Visio örneğinde açık bir pencereyi temsil eder. Bu öğe, DatadiagramML dosyası Visio tarafından ilk kez açıldığında uygulama çalışma alanında kullanıcı arayüzü penceresini tam olarak yeniden oluşturmak için gerekli bilgileri içerir.

```csharp
public class Window
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Window](window/)() | Yapıcı. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | Konteyner kimliği: Page, Sheet veya Master. Yalnızca ContainerType belirtilmişse ilgili ve gereklidir. |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | Aşağıdaki değerlerden biri olabilir: Document, Page veya Master. Yalnızca WindowType Drawing veya Sheet olarak belirtildiğinde geçerlidir. |
| [Document](../../aspose.diagram/window/document/) { get; set; } | Bu pencerede görüntülenen belgenin dosya yolu. Bu öznitelik, WindowType'ı Stencil olarak belirtilen pencereler için ilgilidir. |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | Dinamik ızgara özelliğinin bir belge veya pencere için etkin olup olmadığını belirtir. |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | Belge içinde yapıştırma etkin olduğunda şekillerin yapıştığı nesneleri belirtir. |
| [ID](../../aspose.diagram/window/id/) { get; set; } | Öğenin ebeveyn öğesi içindeki benzersiz kimliği. |
| [Master](../../aspose.diagram/window/master/) { get; set; } | Bu pencere bir master gösteriyorsa Master kimliği. |
| [Page](../../aspose.diagram/window/page/) { get; set; } | Bu pencere bir sayfa gösteriyorsa Sayfa kimliği. Yalnızca WindowType'ın Drawing ve ContainerType'ın Page olarak belirtildiği durumlarda geçerlidir. |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | Bu şablon penceresinin bulunduğu pencerenin kimliği. Yalnızca WindowType'ın Stencil olarak belirtildiği durumlarda geçerlidir. |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | Bu şablon bir belge şablonu değilse yalnızca okuma bayrağı. |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | Kapsayıcıdaki sayfanın kimliği. Yalnızca Kapsayıcı Sheet olarak belirtildiğinde geçerlidir. |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | Bir pencerede bağlantı noktalarının gösterilip gösterilmeyeceğini belirtir. |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | Çizim penceresinde bir ızgaranın gösterilip gösterilmeyeceğini belirtir. |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | Çizim penceresinde kılavuzların gösterilip gösterilmeyeceğini belirtir. |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | Bir pencerede sayfa sonlarının gösterilip gösterilmeyeceğini belirtir. |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | Çizim penceresinde cetvellerin gösterilip gösterilmeyeceğini belirtir. |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | SnapAngle öğelerinin bir koleksiyonunu içerir. |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | Etkin pencere için belirli bir yakalama uzantı ayarının etkin veya devre dışı olup olduğunu belirtir. Değer, aşağıdaki tabloda yer alan değerlerin toplamı olabilir. |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | Pencere içinde yakalama etkin olduğunda şekillerin yapıştığı nesneleri belirtir. Değer, aşağıdaki tabloda yer alan değerlerin toplamı olabilir. |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | Pencerenin üye olduğu birleştirilmiş şablon pencereleri grubunu belirtir. Bu öznitelik yalnızca WindowType özniteliği Stencil olan Window öğeleri için ve yalnızca şablon penceresi birleştirilmiş bir şablon pencereleri grubunun parçasıysa geçerlidir. Aynı birleştirilmiş grubun parçası olan tüm şablon pencereleri aynı StencilGroup öğe değerine sahiptir. |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | Bir pencere içindeki bir grubun içinde şablonun göreli konumunu belirten bir tam sayı içerir. |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | Çizim penceresinin sayfa sekmesi denetiminin genişliğini (çizim penceresinin toplam genişliğinin bir bölümü olarak) belirtir. |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | İsteğe bağlı çift. |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | İsteğe bağlı çift. |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | İsteğe bağlı çift. |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | Pencere dikdörtgeninin yüksekliği. |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | Pencere dikdörtgeninin sol koordinatı. |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | Bu öznitelik aşağıdaki değerlerin toplamı olabilir. |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | Pencere dikdörtgeninin üst koordinatı. |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | Aşağıdakilerden biri olabilecek bir numaralandırılmış değer: Drawing, Sheet, Stencil veya Icon. WindowType='Stencil' olan bir Window öğesi, ebeveyn çizim penceresinden (WindowType='Drawing') sonra ve diğer çizim pencere öğelerinden önce görünmelidir. |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | Pencere dikdörtgeninin genişliği. |

### Ayrıca Bakınız

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


