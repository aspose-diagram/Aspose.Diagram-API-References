---
title: "CheckBoxActiveXControl"
second_title: "Aspose.Diagram per Java Riferimento API"
description: "Rappresenta un controllo ActiveX CheckBox."
type: docs
weight: 49
url: /it/java/com.aspose.diagram/checkboxactivexcontrol/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.ActiveXControlBase](../../com.aspose.diagram/activexcontrolbase), [com.aspose.diagram.ActiveXControl](../../com.aspose.diagram/activexcontrol)
```
public class CheckBoxActiveXControl extends ActiveXControl
```

Rappresenta un controllo ActiveX CheckBox.
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccelerator()](#getAccelerator--) | il tasto di scelta rapida per il controllo. |
| [getAlignment()](#getAlignment--) | la posizione della Caption rispetto al controllo. |
| [getBackOleColor()](#getBackOleColor--) | il colore ole dello sfondo. |
| [getCaption()](#getCaption--) | il testo descrittivo che appare su un controllo. |
| [getClass()](#getClass--) |  |
| [getData()](#getData--) | i dati binari del controllo. |
| [getForeOleColor()](#getForeOleColor--) | il colore ole del primo piano. |
| [getGroupName()](#getGroupName--) | il nome del gruppo. |
| [getHeight()](#getHeight--) | l'altezza del controllo in unità di punti. |
| [getIMEMode()](#getIMEMode--) | la modalità di esecuzione predefinita dell'Input Method Editor per il controllo quando riceve il fuoco. |
| [getMouseIcon()](#getMouseIcon--) | un'icona personalizzata da visualizzare come puntatore del mouse per il controllo. |
| [getMousePointer()](#getMousePointer--) | il tipo di icona visualizzata come puntatore del mouse per il controllo. |
| [getPicture()](#getPicture--) | i dati dell'immagine. |
| [getPicturePosition()](#getPicturePosition--) | la posizione dell'immagine del controllo rispetto alla sua Caption. |
| [getSpecialEffect()](#getSpecialEffect--) | l'effetto speciale del controllo. |
| [getType()](#getType--) | Ottiene il tipo del controllo ActiveX. |
| [getValue()](#getValue--) | Indica se il controllo è selezionato o meno. |
| [getWidth()](#getWidth--) | la larghezza del controllo in unità di punto. |
| [hashCode()](#hashCode--) |  |
| [isAutoSize()](#isAutoSize--) | Indica se il controllo ridimensionerà automaticamente per visualizzare tutto il contenuto. |
| [isChecked()](#isChecked--) | Indica se la casella è selezionata. |
| [isEnabled()](#isEnabled--) | Indica se il controllo può ricevere il focus e rispondere agli eventi generati dall'utente. |
| [isLocked()](#isLocked--) | Indica se i dati nel controllo sono bloccati per la modifica. |
| [isTransparent()](#isTransparent--) | Indica se il controllo è trasparente. |
| [isTripleState()](#isTripleState--) | Indica come il controllo specificato visualizzerà i valori Null. |
| [isWordWrapped()](#isWordWrapped--) | Indica se il contenuto del controllo si avvolge automaticamente alla fine di una riga. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAccelerator(char value)](#setAccelerator-char-) | Per la descrizione di questa proprietà, vedere [getAccelerator()](../../com.aspose.diagram/checkboxactivexcontrol\#getAccelerator--) |
| [setAlignment(int value)](#setAlignment-int-) | Per la descrizione di questa proprietà, vedere [getAlignment()](../../com.aspose.diagram/checkboxactivexcontrol\#getAlignment--) |
| [setAutoSize(boolean value)](#setAutoSize-boolean-) | Per la descrizione di questa proprietà, vedere [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--) |
| [setBackOleColor(int value)](#setBackOleColor-int-) | Per la descrizione di questa proprietà, vedere [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--) |
| [setCaption(String value)](#setCaption-java.lang.String-) | Per la descrizione di questa proprietà, vedere [getCaption()](../../com.aspose.diagram/checkboxactivexcontrol\#getCaption--) |
| [setChecked(boolean value)](#setChecked-boolean-) | Per la descrizione di questa proprietà, vedere [isChecked()](../../com.aspose.diagram/checkboxactivexcontrol\#isChecked--) |
| [setEnabled(boolean value)](#setEnabled-boolean-) | Per la descrizione di questa proprietà, vedere [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--) |
| [setForeOleColor(int value)](#setForeOleColor-int-) | Per la descrizione di questa proprietà, vedere [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--) |
| [setGroupName(String value)](#setGroupName-java.lang.String-) | Per la descrizione di questa proprietà, vedere [getGroupName()](../../com.aspose.diagram/checkboxactivexcontrol\#getGroupName--) |
| [setHeight(double value)](#setHeight-double-) | Per la descrizione di questa proprietà, vedere [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--) |
| [setIMEMode(int value)](#setIMEMode-int-) | Per la descrizione di questa proprietà, vedere [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) |
| [setLocked(boolean value)](#setLocked-boolean-) | Per la descrizione di questa proprietà, vedere [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) |
| [setMouseIcon(byte[] value)](#setMouseIcon-byte---) | Per la descrizione di questa proprietà, vedere [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--) |
| [setMousePointer(int value)](#setMousePointer-int-) | Per la descrizione di questa proprietà, vedere [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--) |
| [setPicture(byte[] value)](#setPicture-byte---) | Per la descrizione di questa proprietà, vedere [getPicture()](../../com.aspose.diagram/checkboxactivexcontrol\#getPicture--) |
| [setPicturePosition(int value)](#setPicturePosition-int-) | Per la descrizione di questa proprietà, vedere [getPicturePosition()](../../com.aspose.diagram/checkboxactivexcontrol\#getPicturePosition--) |
| [setSpecialEffect(int value)](#setSpecialEffect-int-) | Per la descrizione di questa proprietà, vedere [getSpecialEffect()](../../com.aspose.diagram/checkboxactivexcontrol\#getSpecialEffect--) |
| [setTransparent(boolean value)](#setTransparent-boolean-) | Per la descrizione di questa proprietà, vedere [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--) |
| [setTripleState(boolean value)](#setTripleState-boolean-) | Per la descrizione di questa proprietà, vedere [isTripleState()](../../com.aspose.diagram/checkboxactivexcontrol\#isTripleState--) |
| [setValue(int value)](#setValue-int-) | Per la descrizione di questa proprietà, vedere [getValue()](../../com.aspose.diagram/checkboxactivexcontrol\#getValue--) |
| [setWidth(double value)](#setWidth-double-) | Per la descrizione di questa proprietà, vedere [getWidth()](../../com.aspose.diagram/activexcontrolbase\#getWidth--) |
| [setWordWrapped(boolean value)](#setWordWrapped-boolean-) | Per la descrizione di questa proprietà, vedere [isWordWrapped()](../../com.aspose.diagram/checkboxactivexcontrol\#isWordWrapped--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAccelerator() {#getAccelerator--}
```
public char getAccelerator()
```


il tasto di scelta rapida per il controllo.

**Returns:**
char
### getAlignment() {#getAlignment--}
```
public int getAlignment()
```


la posizione della Caption rispetto al controllo.

**Returns:**
int
### getBackOleColor() {#getBackOleColor--}
```
public int getBackOleColor()
```


il colore ole dello sfondo.

**Returns:**
int
### getCaption() {#getCaption--}
```
public String getCaption()
```


il testo descrittivo che appare su un controllo.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getData() {#getData--}
```
public byte[] getData()
```


i dati binari del controllo.

**Returns:**
byte[]
### getForeOleColor() {#getForeOleColor--}
```
public int getForeOleColor()
```


Il colore OLE del primo piano. Non si applica al controllo Image.

**Returns:**
int
### getGroupName() {#getGroupName--}
```
public String getGroupName()
```


il nome del gruppo.

**Returns:**
java.lang.String
### getHeight() {#getHeight--}
```
public double getHeight()
```


l'altezza del controllo in unità di punti.

**Returns:**
double
### getIMEMode() {#getIMEMode--}
```
public int getIMEMode()
```


la modalità di esecuzione predefinita dell'Input Method Editor per il controllo quando riceve il fuoco.

**Returns:**
int
### getMouseIcon() {#getMouseIcon--}
```
public byte[] getMouseIcon()
```


un'icona personalizzata da visualizzare come puntatore del mouse per il controllo.

**Returns:**
byte[]
### getMousePointer() {#getMousePointer--}
```
public int getMousePointer()
```


il tipo di icona visualizzata come puntatore del mouse per il controllo.

**Returns:**
int
### getPicture() {#getPicture--}
```
public byte[] getPicture()
```


i dati dell'immagine.

**Returns:**
byte[]
### getPicturePosition() {#getPicturePosition--}
```
public int getPicturePosition()
```


la posizione dell'immagine del controllo rispetto alla sua Caption.

**Returns:**
int
### getSpecialEffect() {#getSpecialEffect--}
```
public int getSpecialEffect()
```


l'effetto speciale del controllo.

**Returns:**
int
### getType() {#getType--}
```
public int getType()
```


Ottiene il tipo del controllo ActiveX.

**Returns:**
int
### getValue() {#getValue--}
```
public int getValue()
```


Indica se il controllo è selezionato o meno.

**Returns:**
int
### getWidth() {#getWidth--}
```
public double getWidth()
```


la larghezza del controllo in unità di punto.

**Returns:**
double
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isAutoSize() {#isAutoSize--}
```
public boolean isAutoSize()
```


Indica se il controllo ridimensionerà automaticamente per visualizzare tutto il contenuto.

**Returns:**
boolean
### isChecked() {#isChecked--}
```
public boolean isChecked()
```


Indica se la casella è selezionata.

**Returns:**
boolean
### isEnabled() {#isEnabled--}
```
public boolean isEnabled()
```


Indica se il controllo può ricevere il focus e rispondere agli eventi generati dall'utente.

**Returns:**
boolean
### isLocked() {#isLocked--}
```
public boolean isLocked()
```


Indica se i dati nel controllo sono bloccati per la modifica.

**Returns:**
boolean
### isTransparent() {#isTransparent--}
```
public boolean isTransparent()
```


Indica se il controllo è trasparente.

**Returns:**
boolean
### isTripleState() {#isTripleState--}
```
public boolean isTripleState()
```


Indica come il controllo specificato visualizzerà i valori Null.

| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Impostazione | Descrizione |
| True    | Il controllo ciclerà attraverso gli stati per i valori Sì, No e Null. Il controllo appare attenuato (grigio) quando la sua proprietà Value è impostata su Null. |
| False   | (Default) Il controllo ciclerà attraverso gli stati per i valori Sì e No. I valori Null vengono visualizzati come se fossero valori No.                           |

|

**Returns:**
boolean
### isWordWrapped() {#isWordWrapped--}
```
public boolean isWordWrapped()
```


Indica se il contenuto del controllo si avvolge automaticamente alla fine di una riga.

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAccelerator(char value) {#setAccelerator-char-}
```
public void setAccelerator(char value)
```


Per la descrizione di questa proprietà, vedere [getAccelerator()](../../com.aspose.diagram/checkboxactivexcontrol\#getAccelerator--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | char |  |

### setAlignment(int value) {#setAlignment-int-}
```
public void setAlignment(int value)
```


Per la descrizione di questa proprietà, vedere [getAlignment()](../../com.aspose.diagram/checkboxactivexcontrol\#getAlignment--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setAutoSize(boolean value) {#setAutoSize-boolean-}
```
public void setAutoSize(boolean value)
```


Per la descrizione di questa proprietà, vedere [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setBackOleColor(int value) {#setBackOleColor-int-}
```
public void setBackOleColor(int value)
```


Per la descrizione di questa proprietà, vedere [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setCaption(String value) {#setCaption-java.lang.String-}
```
public void setCaption(String value)
```


Per la descrizione di questa proprietà, vedere [getCaption()](../../com.aspose.diagram/checkboxactivexcontrol\#getCaption--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setChecked(boolean value) {#setChecked-boolean-}
```
public void setChecked(boolean value)
```


Per la descrizione di questa proprietà, vedere [isChecked()](../../com.aspose.diagram/checkboxactivexcontrol\#isChecked--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setEnabled(boolean value) {#setEnabled-boolean-}
```
public void setEnabled(boolean value)
```


Per la descrizione di questa proprietà, vedere [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setForeOleColor(int value) {#setForeOleColor-int-}
```
public void setForeOleColor(int value)
```


Per la descrizione di questa proprietà, vedere [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setGroupName(String value) {#setGroupName-java.lang.String-}
```
public void setGroupName(String value)
```


Per la descrizione di questa proprietà, vedere [getGroupName()](../../com.aspose.diagram/checkboxactivexcontrol\#getGroupName--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setHeight(double value) {#setHeight-double-}
```
public void setHeight(double value)
```


Per la descrizione di questa proprietà, vedere [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | double |  |

### setIMEMode(int value) {#setIMEMode-int-}
```
public void setIMEMode(int value)
```


Per la descrizione di questa proprietà, vedere [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setLocked(boolean value) {#setLocked-boolean-}
```
public void setLocked(boolean value)
```


Per la descrizione di questa proprietà, vedere [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setMouseIcon(byte[] value) {#setMouseIcon-byte---}
```
public void setMouseIcon(byte[] value)
```


Per la descrizione di questa proprietà, vedere [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | byte[] |  |

### setMousePointer(int value) {#setMousePointer-int-}
```
public void setMousePointer(int value)
```


Per la descrizione di questa proprietà, vedere [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setPicture(byte[] value) {#setPicture-byte---}
```
public void setPicture(byte[] value)
```


Per la descrizione di questa proprietà, vedere [getPicture()](../../com.aspose.diagram/checkboxactivexcontrol\#getPicture--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | byte[] |  |

### setPicturePosition(int value) {#setPicturePosition-int-}
```
public void setPicturePosition(int value)
```


Per la descrizione di questa proprietà, vedere [getPicturePosition()](../../com.aspose.diagram/checkboxactivexcontrol\#getPicturePosition--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setSpecialEffect(int value) {#setSpecialEffect-int-}
```
public void setSpecialEffect(int value)
```


Per la descrizione di questa proprietà, vedere [getSpecialEffect()](../../com.aspose.diagram/checkboxactivexcontrol\#getSpecialEffect--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setTransparent(boolean value) {#setTransparent-boolean-}
```
public void setTransparent(boolean value)
```


Per la descrizione di questa proprietà, vedere [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setTripleState(boolean value) {#setTripleState-boolean-}
```
public void setTripleState(boolean value)
```


Per la descrizione di questa proprietà, vedere [isTripleState()](../../com.aspose.diagram/checkboxactivexcontrol\#isTripleState--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setValue(int value) {#setValue-int-}
```
public void setValue(int value)
```


Per la descrizione di questa proprietà, vedere [getValue()](../../com.aspose.diagram/checkboxactivexcontrol\#getValue--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setWidth(double value) {#setWidth-double-}
```
public void setWidth(double value)
```


Per la descrizione di questa proprietà, vedere [getWidth()](../../com.aspose.diagram/activexcontrolbase\#getWidth--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | double |  |

### setWordWrapped(boolean value) {#setWordWrapped-boolean-}
```
public void setWordWrapped(boolean value)
```


Per la descrizione di questa proprietà, vedere [isWordWrapped()](../../com.aspose.diagram/checkboxactivexcontrol\#isWordWrapped--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

