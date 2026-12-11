---
title: "Фигура"
second_title: "Aspose.Diagram for Java API Reference"
description: "Содержит элементы, определяющие форму на главной странице или в элементе группы форм."
type: docs
weight: 378
url: /ru/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

Содержит элементы, определяющие форму в элементе Master, Page или групповой форме.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [Shape()](#Shape--) | Конструктор. |
## Методы

| Метод | Описание |
| --- | --- |
| [bringForward()](#bringForward--) | Перемещает форму вперёд на одну позицию в порядке z-слоя. |
| [bringToFront()](#bringToFront--) | Перемещает форму в начало порядка z-слоя. |
| [centerDrawing()](#centerDrawing--) | Центрировать форму относительно размеров страницы |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | Возвращает массив, содержащий идентификаторы (ID) форм, подключённых к данной форме. |
| [convertToGroup()](#convertToGroup--) | Преобразует выделение или объект из другого приложения (связанный или встроенный объект) в группу. |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | Возвращает массив, содержащий идентификаторы форм, зависящих от формы. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | Получает элемент управления ActiveX. |
| [getActs()](#getActs--) | Содержит коллекцию элементов Act. |
| [getAlign()](#getAlign--) | Указывает выравнивание фигуры относительно направляющей или точки направляющей, к которой фигура приклеена. |
| [getChars()](#getChars--) | Содержит коллекцию элементов Char. |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | Содержит строковое значение пути обрезки. |
| [getConnectionABCDs()](#getConnectionABCDs--) | Содержит коллекцию элементов ConnectionABCD. |
| [getConnections()](#getConnections--) | Содержит коллекцию элементов Connection. |
| [getConnectorRule()](#getConnectorRule--) | Возвращает connectorRule, содержащий идентификатор формы и соединение, подключённые к форме. |
| [getConnectorsType()](#getConnectorsType--) | Получить тип соединителей |
| [getContainerProperties()](#getContainerProperties--) | Содержит ContainerProperties формы. |
| [getControlData()](#getControlData--) | Получает данные элемента управления. |
| [getControls()](#getControls--) | Содержит коллекцию элементов Control. |
| [getData1()](#getData1--) | Содержит произвольное строковое значение, используемое для предоставления дополнительной информации о форме. |
| [getData2()](#getData2--) | Содержит произвольное строковое значение, используемое для предоставления дополнительной информации о форме. |
| [getData3()](#getData3--) | Содержит произвольное строковое значение, используемое для предоставления дополнительной информации о форме. |
| [getDel()](#getDel--) | Флаг, указывающий, удалён ли элемент локально. |
| [getDiagram()](#getDiagram--) | Корневой элемент иерархии объектов Visio. |
| [getDisplayText()](#getDisplayText--) | Получить текст, отображаемый в интерфейсе |
| [getEvent()](#getEvent--) | Содержит элементы, задающие формулы, управляющие событиями фигур. |
| [getFields()](#getFields--) | Содержит коллекцию элементов Field. |
| [getFill()](#getFill--) | Содержит текущие значения форматирования заливки для фигуры и её теневой проекции, включая узор, цвет переднего плана и цвет фона. |
| [getFillStyle()](#getFillStyle--) | StyleSheet, из которого эта форма наследует параметры заливки. |
| [getForeign()](#getForeign--) | Содержит элементы, задающие ширину и высоту объекта из другой программы, используемого в документе Microsoft Visio. |
| [getForeignData()](#getForeignData--) | Содержит BLOB данных изображения, закодированный в MIME (Multipurpose Internet Mail Extensions), например, Windows метафайл, растровое изображение или данные OLE. |
| [getGeoms()](#getGeoms--) | Содержит коллекцию элементов Geom. |
| [getGroup()](#getGroup--) | Содержит элементы, управляющие тем, как добавлять фигуры в группу, перемещать её членов и выбирать группы. |
| [getHelp()](#getHelp--) | Содержит элементы, указывающие тему справочного файла элемента Shape и информацию об авторских правах. |
| [getHyperlinks()](#getHyperlinks--) | Содержит коллекцию элементов Hyperlink. |
| [getID()](#getID--) | Уникальный идентификатор элемента в пределах его родительского элемента. |
| [getImage()](#getImage--) | Содержит значения гаммы, яркости, контрастности, размытия, резкости, шумоподавления и прозрачности для растрового изображения. |
| [getInheritActs()](#getInheritActs--) | Содержит действия для формы, наследуемые от основной формы. |
| [getInheritChars()](#getInheritChars--) | Содержит символьные значения для формы, наследуемые от основной формы. |
| [getInheritConnections()](#getInheritConnections--) | Содержит соединения для формы, наследуемые от основной формы. |
| [getInheritControls()](#getInheritControls--) | Содержит элементы управления для фигуры, наследуемой от главной фигуры. |
| [getInheritEvent()](#getInheritEvent--) | Содержит событие для фигуры, наследуемой от главной фигуры. |
| [getInheritFields()](#getInheritFields--) | Содержит поля для фигуры, наследуемой от главной фигуры. |
| [getInheritFill()](#getInheritFill--) | Содержит значения заливки для фигуры, наследуемой от родительского стиля и главной фигуры. |
| [getInheritGeoms()](#getInheritGeoms--) | Содержит значения Geoms для фигуры, наследуемой от главной фигуры. |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | Содержит справку для фигуры, наследуемой от главной фигуры. |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | Содержит гиперссылки для фигуры, наследуемой от главной фигуры. |
| [getInheritLayerMem()](#getInheritLayerMem--) | Содержит LayerMem для фигуры, наследуемой от главной фигуры. |
| [getInheritLayout()](#getInheritLayout--) | Содержит макет для фигуры, наследуемой от главной фигуры. |
| [getInheritLine()](#getInheritLine--) | Содержит значения форматирования линий для фигуры, наследуемой от родительского стиля и главной фигуры. |
| [getInheritMisc()](#getInheritMisc--) | Содержит Misc для фигуры, наследуемой от главной фигуры. |
| [getInheritParas()](#getInheritParas--) | Содержит параграфы для фигуры, наследуемой от родительского стиля и главной фигуры. |
| [getInheritProps()](#getInheritProps--) | Содержит свойства для фигуры, наследуемой от главной фигуры. |
| [getInheritProtection()](#getInheritProtection--) | Содержит защиту для фигуры, наследуемой от главной фигуры. |
| [getInheritScratchs()](#getInheritScratchs--) | Содержит черновики для фигуры, наследуемой от главной фигуры. |
| [getInheritTabs()](#getInheritTabs--) | Содержит вкладки для фигуры, наследуемой от родительского стиля и главной фигуры. |
| [getInheritTextBlock()](#getInheritTextBlock--) | Содержит значения текстовых блоков для фигуры, наследуемой от родительского стиля и главной фигуры. |
| [getInheritTextXForm()](#getInheritTextXForm--) | Содержит значения textxform для фигуры, наследуемой от родительского стиля и главной фигуры. |
| [getInheritUsers()](#getInheritUsers--) | Содержит пользователей для фигуры, наследуемой от главной фигуры. |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | Содержит элемент LayerMember, который указывает каждый слой, к которому назначена форма. |
| [getLayout()](#getLayout--) | Содержит элементы, управляющие размещением форм и настройками маршрутизации соединителей. |
| [getLine()](#getLine--) | Содержит элементы, управляющие атрибутами линии для фигуры, такими как шаблон, толщина и цвет. |
| [getLineStyle()](#getLineStyle--) | Таблица стилей, из которой эта фигура наследует форматирование линий |
| [getMaster()](#getMaster--) | Главный объект, из которого фигура наследует свои данные. |
| [getMasterShape()](#getMasterShape--) | Этот атрибут может присутствовать только в фигурах, являющихся членами групповой фигуры, где группа является экземпляром мастера. |
| [getMisc()](#getMisc--) | Содержит элементы, указывающие тему справочного файла элемента Shape и информацию об авторских правах. |
| [getName()](#getName--) | Имя элемента. |
| [getNameU()](#getNameU--) | Универсальное имя элемента. |
| [getOneD()](#getOneD--) | Определяет, ведёт ли фигура себя как одноразмерный (1‑D) объект. |
| [getPage()](#getPage--) | Корневой элемент иерархии объектов Visio. |
| [getParas()](#getParas--) | Содержит коллекцию элементов Para. |
| [getParentShape()](#getParentShape--) | Родитель фигуры. |
| [getProps()](#getProps--) | Содержит коллекцию элементов Prop. |
| [getProtection()](#getProtection--) | Блокировка помогает предотвратить случайные изменения фигуры, но не препятствует Microsoft Visio сбрасывать значения в других обстоятельствах. |
| [getPureText()](#getPureText--) | Получить строку текста |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | Возвращает RelationFlag, который представляет отношение одной фигуры к другой фигуре. |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | Возвращает RelationShapeCollection, который представляет отношения фигур одной фигуры. |
| [getRootShape()](#getRootShape--) | Возвращает верхнеуровневую фигуру экземпляра, если эта фигура является частью главного экземпляра. |
| [getScratchs()](#getScratchs--) | Содержит коллекцию элементов Scratch. |
| [getShapes()](#getShapes--) | Содержит коллекцию элементов Shape. |
| [getSmartTagDefs()](#getSmartTagDefs--) | Содержит коллекцию элементов SmartTagDef. |
| [getTabsCollection()](#getTabsCollection--) | Содержит коллекцию элементов Tab. |
| [getText()](#getText--) | Содержит текст фигуры. |
| [getTextBlock()](#getTextBlock--) | Содержит элементы, определяющие выравнивание, отступы и позиции табуляции по умолчанию текста в блоке текста фигуры. |
| [getTextStyle()](#getTextStyle--) | StyleSheet, из которого эта фигура наследует форматирование текста. |
| [getTextXForm()](#getTextXForm--) | Содержит элементы, указывающие информацию о позиционировании блока текста фигуры. |
| [getThreeDFormat()](#getThreeDFormat--) | Получает ThreeDFormat. |
| [getTwoD()](#getTwoD--) | Определяет, ведёт ли фигура себя как двумерный (2‑D) объект. |
| [getType()](#getType--) | Тип фигуры. |
| [getUniqueID()](#getUniqueID--) | GUID (глобальный уникальный идентификатор), назначенный фигуре. |
| [getUsers()](#getUsers--) | Содержит коллекцию элементов User. |
| [getXForm()](#getXForm--) | Содержит элементы, указывающие общую информацию о позиционировании фигуры. |
| [getXForm1D()](#getXForm1D--) | Содержит координаты x и y начальной и конечной точек 1‑мерной фигуры. |
| [getZOrderIndex()](#getZOrderIndex--) | Возвращает индекс фигуры в порядке z, исключая направляющую фигуру. |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | Возвращает массив, содержащий идентификаторы фигур, приклеенных к фигуре. |
| [hasThemeColor()](#hasThemeColor--) | Получает, имеет ли фигура цвет темы. |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | Указывает, соединены ли эти две фигуры. |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | Указывает, содержит ли эта фигура другую фигуру. |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | Указывает, приклеены ли эти две фигуры. |
| [isInGroup()](#isInGroup--) | Указывает, находится ли эта фигура в групповой фигуре. |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | Указывает, пересекает ли эта фигура другую фигуру. |
| [move(double dX, double dY)](#move-double-double-) | Перемещает фигуру на dX и dY дюймов от текущей позиции. |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | Перемещает фигуру в новую абсолютную позицию на странице. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | Обновляет позицию фигуры, включая xform, connection и geom, при изменении текста фигуры или других. |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | Заменить строку текста фигуры. |
| [sendBackward()](#sendBackward--) | Перемещает фигуру назад на одну позицию в порядке z. |
| [sendToBack()](#sendToBack--) | Перемещает фигуру в конец порядка z. |
| [setAngle(double angle)](#setAngle-double-) | Устанавливает новый угол фигуры. |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | Для описания этого свойства, пожалуйста, см. [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | Установить значение кода перехода и значение стиля перехода для соединителя |
| [setConnectorsType(int type)](#setConnectorsType-int-) | Установить тип соединителей |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | Для описания этого свойства, пожалуйста, смотрите [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) |
| [setData1(String value)](#setData1-java.lang.String-) | Для описания этого свойства, пожалуйста, смотрите [getData1()](../../com.aspose.diagram/shape\#getData1--) |
| [setData2(String value)](#setData2-java.lang.String-) | Для описания этого свойства, пожалуйста, смотрите [getData2()](../../com.aspose.diagram/shape\#getData2--) |
| [setData3(String value)](#setData3-java.lang.String-) | Для описания этого свойства, пожалуйста, смотрите [getData3()](../../com.aspose.diagram/shape\#getData3--) |
| [setDel(int value)](#setDel-int-) | Для описания этого свойства, пожалуйста, смотрите [getDel()](../../com.aspose.diagram/shape\#getDel--) |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | Для описания этого свойства, пожалуйста, смотрите [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | Для описания этого свойства, пожалуйста, смотрите [getEvent()](../../com.aspose.diagram/shape\#getEvent--) |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | Для описания этого свойства, пожалуйста, смотрите [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) |
| [setHeight(double height)](#setHeight-double-) | Устанавливает новую высоту фигуры. |
| [setID(long value)](#setID-long-) | Для описания этого свойства, пожалуйста, смотрите [getID()](../../com.aspose.diagram/shape\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | Для описания этого свойства, пожалуйста, смотрите [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | Для описания этого свойства, пожалуйста, смотрите [getMaster()](../../com.aspose.diagram/shape\#getMaster--) |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | Для описания этого свойства, пожалуйста, смотрите [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) |
| [setName(String value)](#setName-java.lang.String-) | Для описания этого свойства, пожалуйста, смотрите [getName()](../../com.aspose.diagram/shape\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Для описания этого свойства, пожалуйста, смотрите [getNameU()](../../com.aspose.diagram/shape\#getNameU--) |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | Для описания этого свойства, пожалуйста, смотрите [getPage()](../../com.aspose.diagram/shape\#getPage--) |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | Для описания этого свойства, пожалуйста, смотрите [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | Применить предустановленную тему к этой фигуре |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | Применить предустановленный вариант темы быстрый стиль к этой фигуре |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | Применить предустановленный вариант темы быстрый стиль к этой фигуре, как варианты стилей темы в раскрывающемся списке стилей фигур |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | Применить предустановленный вариант темы к этой фигуре |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | Для описания этого свойства, пожалуйста, смотрите [getProps()](../../com.aspose.diagram/shape\#getProps--) |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | Для описания этого свойства, пожалуйста, смотрите [getText()](../../com.aspose.diagram/shape\#getText--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | Для описания этого свойства см. [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) |
| [setTwoD(boolean value)](#setTwoD-boolean-) | Для описания этого свойства см. [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) |
| [setType(int value)](#setType-int-) | Для описания этого свойства см. [getType()](../../com.aspose.diagram/shape\#getType--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | Для описания этого свойства см. [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) |
| [setWidth(double width)](#setWidth-double-) | Устанавливает новую ширину фигуры. |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | Для описания этого свойства см. [getXForm()](../../com.aspose.diagram/shape\#getXForm--) |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | Для описания этого свойства см. [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | Создаёт HTML фигуры и сохраняет его в поток в указанном формате. |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | Создаёт HTML фигуры и сохраняет его в поток в указанном формате. |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | Создаёт HTML и сохраняет его в файл. |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | Создаёт изображение фигуры и сохраняет его в поток в указанном формате. |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | Создаёт изображение фигуры и сохраняет его в поток в указанном формате. |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | Создаёт изображение фигуры и сохраняет его в файл. |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | Создаёт PDF фигуры и сохраняет его в поток. |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | Создаёт PDF фигуры и сохраняет его в поток. |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | Сохраняет фигуру в PDF‑файл. |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | Сохраняет фигуру в SVG‑файл. |
| [ungroup()](#ungroup--) | Разгруппировать фигуру |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


Конструктор.

### bringForward() {#bringForward--}
```
public void bringForward()
```


Перемещает форму вперёд на одну позицию в порядке z-слоя.

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


Перемещает форму в начало порядка z-слоя.

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


Центрировать форму относительно размеров страницы

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


Возвращает массив, содержащий идентификаторы (ID) форм, подключённых к данной форме.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| флаг | int | Фильтрует массив возвращённых идентификаторов фигур по направленности соединителей. См. Remarks для возможных значений Aspose.Diagram.ConnectedShapesFlags. |
| categoryFilter | java.lang.String | Фильтрует массив возвращённых идентификаторов фигур, ограничивая его идентификаторами фигур, соответствующих указанной строке категории categoryString. |

**Returns:**
long[] — массив идентификаторов.
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


Преобразует выделение или объект из другого приложения (связанный или встроенный объект) в группу.

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | Исходная фигура |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


Возвращает массив, содержащий идентификаторы форм, зависящих от формы.

**Returns:**
long[] — массив идентификаторов.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


Получает элемент управления ActiveX.

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


Содержит коллекцию элементов Act.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


Указывает выравнивание фигуры относительно направляющей или точки привязки, к которой фигура приклеена. Элемент Align появляется только для фигур, приклеенных к направляющим или точкам привязки.

**Returns:**
[Align](../../com.aspose.diagram/align)
### getChars() {#getChars--}
```
public CharCollection getChars()
```


Содержит коллекцию элементов Char.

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


Содержит строковое значение пути обрезки.

**Returns:**
java.lang.String
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


Содержит коллекцию элементов ConnectionABCD.

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Содержит коллекцию элементов Connection.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


Возвращает connectorRule, содержащий идентификатор формы и соединение, подключённые к форме.

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


Получить тип соединителей

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


Содержит ContainerProperties формы.

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


Получает данные элемента управления.

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


Содержит коллекцию элементов Control.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


Содержит произвольное строковое значение, используемое для предоставления дополнительной информации о форме.

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


Содержит произвольное строковое значение, используемое для предоставления дополнительной информации о форме.

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


Содержит произвольное строковое значение, используемое для предоставления дополнительной информации о форме.

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


Флаг, указывающий, удалён ли элемент локально. Значение 1 означает, что элемент удалён локально.

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


Корневой элемент иерархии объектов Visio.

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


Получить текст, отображаемый в интерфейсе

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


Содержит элементы, задающие формулы, управляющие событиями фигур.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


Содержит коллекцию элементов Field.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getFill() {#getFill--}
```
public Fill getFill()
```


Содержит текущие значения форматирования заливки для фигуры и её теневой проекции, включая узор, цвет переднего плана и цвет фона.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


StyleSheet, из которого эта форма наследует параметры заливки.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Содержит элементы, указывающие ширину и высоту объекта из другой программы, используемого в документе Microsoft Visio. Также включает элементы, указывающие расстояние смещения изображения объекта внутри его границ.

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Содержит BLOB данных изображения, закодированный в MIME (Multipurpose Internet Mail Extensions), например, Windows метафайл, растровое изображение или данные OLE.

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


Содержит коллекцию элементов Geom.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


Содержит элементы, управляющие тем, как добавлять фигуры в группу, перемещать её членов и выбирать группы.

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


Содержит элементы, указывающие тему справочного файла элемента Shape и информацию об авторских правах.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Содержит коллекцию элементов Hyperlink.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


Уникальный идентификатор элемента в пределах его родительского элемента.

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


Содержит значения гаммы, яркости, контрастности, размытия, резкости, шумоподавления и прозрачности для растрового изображения.

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


Содержит действия для формы, наследуемые от основной формы.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


Содержит символьные значения для формы, наследуемые от основной формы.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


Содержит соединения для формы, наследуемые от основной формы.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


Содержит элементы управления для фигуры, наследуемой от главной фигуры.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


Содержит событие для фигуры, наследуемой от главной фигуры.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


Содержит поля для фигуры, наследуемой от главной фигуры.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


Содержит значения заливки для фигуры, наследуемой от родительского стиля и главной фигуры.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


Содержит значения Geoms для фигуры, наследуемой от главной фигуры.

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


Содержит справку для фигуры, наследуемой от главной фигуры.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


Содержит гиперссылки для фигуры, наследуемой от главной фигуры.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


Содержит LayerMem для фигуры, наследуемой от главной фигуры.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


Содержит макет для фигуры, наследуемой от главной фигуры.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


Содержит значения форматирования линий для фигуры, наследуемой от родительского стиля и главной фигуры.

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


Содержит Misc для фигуры, наследуемой от главной фигуры.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


Содержит параграфы для фигуры, наследуемой от родительского стиля и главной фигуры.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


Содержит свойства для фигуры, наследуемой от главной фигуры.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


Содержит защиту для фигуры, наследуемой от главной фигуры.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


Содержит черновики для фигуры, наследуемой от главной фигуры.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


Содержит вкладки для фигуры, наследуемой от родительского стиля и главной фигуры.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


Содержит значения текстовых блоков для фигуры, наследуемой от родительского стиля и главной фигуры.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


Содержит значения textxform для фигуры, наследуемой от родительского стиля и главной фигуры.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


Содержит пользователей для фигуры, наследуемой от главной фигуры.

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


Содержит элемент LayerMember, который указывает каждый слой, к которому назначена форма.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


Содержит элементы, управляющие размещением форм и настройками маршрутизации соединителей.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


Содержит элементы, управляющие атрибутами линии для фигуры, такими как узор, толщина и цвет. Эти элементы определяют, форматированы ли концы линии (например, со стрелкой), размер форматов концов линии, радиус скругляющего круга, применяемого к линии, и стиль окончания линии (округлое или квадратное).

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


Таблица стилей, из которой эта фигура наследует форматирование линий

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


Главный объект, из которого фигура наследует свои данные.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


Этот атрибут может присутствовать только в фигурах, являющихся членами групповой фигуры, при этом группа является экземпляром шаблона. Атрибут содержит идентификатор, ссылающийся на соответствующую подфигуру в шаблоне.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


Содержит элементы, указывающие тему справочного файла элемента Shape и информацию об авторских правах.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getName() {#getName--}
```
public String getName()
```


Имя элемента.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


Универсальное имя элемента.

**Returns:**
java.lang.String
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


Определяет, ведёт ли себя фигура как одноразмерный (1‑D) объект. Только для чтения.

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


Корневой элемент иерархии объектов Visio.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Содержит коллекцию элементов Para.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


Родитель фигуры.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Содержит коллекцию элементов Prop.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


Блокировка помогает предотвратить случайные изменения фигуры, но не препятствует Microsoft Visio сбрасывать значения в других случаях. Она также не защищает от изменений, внесённых в окне ShapeSheet.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


Получить строку текста

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


Возвращает RelationFlag, который представляет отношение одной фигуры к другой фигуре.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | Фигура |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


Возвращает RelationShapeCollection, который представляет отношения фигур одной фигуры.

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


Возвращает верхнеуровневую фигуру экземпляра, если эта фигура является частью экземпляра шаблона. Только для чтения.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Содержит коллекцию элементов Scratch.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Содержит коллекцию элементов Shape.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


Содержит коллекцию элементов SmartTagDef.

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Содержит коллекцию элементов Tab.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


Содержит текст фигуры.

**Returns:**
[Text](../../com.aspose.diagram/text)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


Содержит элементы, определяющие выравнивание, отступы и позиции табуляции по умолчанию текста в блоке текста фигуры.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


StyleSheet, из которого эта фигура наследует форматирование текста.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


Содержит элементы, указывающие информацию о позиционировании блока текста фигуры.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


Получает ThreeDFormat.

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


Определяет, ведёт ли фигура себя как двумерный (2‑D) объект.

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


Тип фигуры. Может принимать одно из следующих значений: Group, Shape, Guide или Foreign.

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


GUID (глобальный уникальный идентификатор), назначенный фигуре.

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


Содержит коллекцию элементов User.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


Содержит элементы, указывающие общую информацию о позиционировании фигуры.

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


Содержит координаты x и y начальной и конечной точек 1‑D фигуры. Этот элемент присутствует только для 1‑D фигур.

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


Возвращает индекс фигуры в порядке z, исключая направляющую фигуру.

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


Возвращает массив, содержащий идентификаторы фигур, приклеенных к фигуре.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| флаг | int | Размерность и направленность точек соединения фигур, которые нужно вернуть. См. замечания для возможных значений Aspose.Diagram.GluedShapesFlags. |
| categoryFilter | java.lang.String | Фильтрует массив возвращённых идентификаторов фигур, ограничивая его идентификаторами фигур, соответствующих указанной строке категории categoryString. |
| otherShape | [Shape](../../com.aspose.diagram/shape) | Необязательно: дополнительная фигура, к которой также должны быть приклеены возвращаемые фигуры, может быть [Shape](../../com.aspose.diagram/shape) или null. |

**Returns:**
long[] — массив идентификаторов.
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


Получает, имеет ли фигура цвет темы.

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


Указывает, соединены ли эти две фигуры.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | фигура |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


Указывает, содержит ли эта фигура другую фигуру.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


Указывает, приклеены ли эти две фигуры.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | фигура |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


Указывает, находится ли эта фигура в групповой фигуре.

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


Указывает, пересекает ли эта фигура другую фигуру.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


Перемещает фигуру на dX и dY дюймов от текущей позиции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dX | double | Смещение по X double. |
| dY | double | Смещение по Y double. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


Перемещает фигуру в новую абсолютную позицию на странице.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| newPinX | double | Новая координата X пина фигуры (центр вращения) относительно начала координат её родителя double. |
| newPinY | double | Новая координата Y пина фигуры (центр вращения) относительно начала координат её родителя double. |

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


Обновляет позицию фигуры, включая xform, connection и geom при изменении текста фигуры или других. Мы собираем данные фигуры, такие как её текст, затем вычисляем позицию фигуры. Этот метод используется только для обновления данных фигуры.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


Заменить строку текста фигуры.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


Перемещает фигуру назад на одну позицию в порядке z.

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


Перемещает фигуру в конец порядка z.

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


Устанавливает новый угол фигуры. Единица измерения угла — радиан.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| angle | double | Новый угол, единица измерения которого — радиан, а не градус double. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


Для описания этого свойства, пожалуйста, см. [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


Установить значение кода перехода и значение стиля перехода для соединителя

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| код | int | Значение кода перехода |
| стиль | int | Стиль кода перехода |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


Установить тип соединителей

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| тип | int | Значение типа соединителей |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


Для описания этого свойства, пожалуйста, смотрите [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


Для описания этого свойства, пожалуйста, смотрите [getData1()](../../com.aspose.diagram/shape\#getData1--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


Для описания этого свойства, пожалуйста, смотрите [getData2()](../../com.aspose.diagram/shape\#getData2--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


Для описания этого свойства, пожалуйста, смотрите [getData3()](../../com.aspose.diagram/shape\#getData3--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Для описания этого свойства, пожалуйста, смотрите [getDel()](../../com.aspose.diagram/shape\#getDel--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


Для описания этого свойства, пожалуйста, смотрите [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


Для описания этого свойства, пожалуйста, смотрите [getEvent()](../../com.aspose.diagram/shape\#getEvent--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


Для описания этого свойства, пожалуйста, смотрите [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


Устанавливает новую высоту фигуры.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| высота | double | Новая высота double. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Для описания этого свойства, пожалуйста, смотрите [getID()](../../com.aspose.diagram/shape\#getID--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


Для описания этого свойства, пожалуйста, смотрите [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


Для описания этого свойства, пожалуйста, смотрите [getMaster()](../../com.aspose.diagram/shape\#getMaster--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


Для описания этого свойства, пожалуйста, смотрите [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Для описания этого свойства, пожалуйста, смотрите [getName()](../../com.aspose.diagram/shape\#getName--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Для описания этого свойства, пожалуйста, смотрите [getNameU()](../../com.aspose.diagram/shape\#getNameU--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


Для описания этого свойства, пожалуйста, смотрите [getPage()](../../com.aspose.diagram/shape\#getPage--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


Для описания этого свойства, пожалуйста, смотрите [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


Применить предустановленную тему к этой фигуре

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


Применить предустановленный вариант темы быстрый стиль к этой фигуре

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


Применить предустановленный вариант темы быстрый стиль к этой фигуре, как варианты стилей темы в раскрывающемся списке стилей фигур

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| styleIndex | int | строка матрицы стилей |
| colorIndex | int | столбец матрицы стилей |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


Применить предустановленный вариант темы к этой фигуре

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


Для описания этого свойства, пожалуйста, смотрите [getProps()](../../com.aspose.diagram/shape\#getProps--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


Для описания этого свойства, пожалуйста, смотрите [getText()](../../com.aspose.diagram/shape\#getText--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


Для описания этого свойства см. [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


Для описания этого свойства см. [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


Для описания этого свойства см. [getType()](../../com.aspose.diagram/shape\#getType--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


Для описания этого свойства см. [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


Устанавливает новую ширину фигуры.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ширина | double | Новое widthdouble. |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


Для описания этого свойства см. [getXForm()](../../com.aspose.diagram/shape\#getXForm--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


Для описания этого свойства см. [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


Создаёт HTML фигуры и сохраняет его в поток в указанном формате.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Выходной поток. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Дополнительные параметры создания html |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


Создаёт HTML фигуры и сохраняет его в поток в указанном формате.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Выходной поток. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | Дополнительные параметры создания html |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


Создаёт HTML и сохраняет его в файл.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла с полным путём. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | параметры сохранения html |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


Создаёт изображение фигуры и сохраняет его в поток в указанном формате.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Выходной поток. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Дополнительные параметры создания изображения |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


Создаёт изображение фигуры и сохраняет его в поток в указанном формате.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Выходной поток. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Дополнительные параметры создания изображения |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


Создаёт изображение фигуры и сохраняет его в файл. Расширение имени файла определяет формат изображения.

Формат изображения задаётся использованием расширения имени файла. Например, если указать "myfile.png", изображение будет сохранено в формате PNG. Распознаются следующие расширения файлов: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| imageFile | java.lang.String | Имя файла изображения с полным путём. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | Дополнительные параметры создания изображения |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


Создаёт PDF фигуры и сохраняет его в поток.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Выходной поток. |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


Создаёт PDF фигуры и сохраняет его в поток.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Выходной поток. |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


Сохраняет фигуру в PDF‑файл.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | имя pdf‑файла с полным путём |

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


Сохраняет фигуру в SVG‑файл.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | имя svg‑файла с полным путём |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | Параметры сохранения Svg |

### ungroup() {#ungroup--}
```
public void ungroup()
```


Разгруппировать фигуру

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

