---
layout: default-layout
title: LocalizedTextLinesUnit - Dynamsoft Label Recognizer Module .NET Edition API Reference
description: API reference for the LocalizedTextLinesUnit class in Dynamsoft Label Recognizer .NET Edition, which represents an intermediate result unit containing all localized text lines detected in an image.
keywords: Localized text lines unit
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
---

# LocalizedTextLinesUnit

The `LocalizedTextLinesUnit` class represents a unit that contains localized text lines. It inherits from the `IntermediateResultUnit` class.

## Definition

*Namespace:* Dynamsoft.DLR.intermediate_results


```csharp
class LocalizedTextLinesUnit : IntermediateResultUnit, IEnumerable<LocalizedTextLineElement>
```

*Inheritance:* [IntermediateResultUnit]({{ site.dcvb_dotnet_api }}core/intermediate-results/intermediate-result-unit.html) -> LocalizedTextLinesUnit

## Methods

| Method                            | Description |
|-----------------------------------|-------------|
| [`GetCount`](#getcount)           | Gets the number of localized text lines in the unit.|
| [`GetLocalizedTextLine`](#getlocalizedtextline) | Gets a specific localized text line element.|
| [`GetLocalizedTextLines`](#getlocalizedtextlines) | Gets all localized text line elements.|
| [`RemoveAllLocalizedTextLines`](#removealllocalizedtextlines) | Removes all localized text lines.|
| [`RemoveLocalizedTextLine`](#removelocalizedtextline) | Removes the localized text line at the specified index.|
| [`AddLocalizedTextLine`](#addlocalizedtextline) | Adds a localized text line.|
| [`SetLocalizedTextLine`](#setlocalizedtextline) | Sets the localized text line at the specified index.|
| [`GetAuxiliaryRegionElements`](#getauxiliaryregionelements) | Gets all auxiliary region elements. |
| [`SetAuxiliaryRegionElement`](#setauxiliaryregionelement) | Sets the auxiliary region element at the specified index. |
| [`AddAuxiliaryRegionElement`](#addauxiliaryregionelement) | Adds a new auxiliary region element to this unit. |
| [`RemoveAuxiliaryRegionElement`](#removeauxiliaryregionelement) | Removes the auxiliary region element at the specified index. |
| [`RemoveAllAuxiliaryRegionElements`](#removeallauxiliaryregionelements) | Removes all auxiliary region elements from this unit. |
| [`Clone`](#clone) | Creates a copy of the intermediate result unit. |
| [`Count`](#count) | Gets the number of localized text lines in the collection. |
| [`This`](#this) | Gets the localized text line at the specified index. |
| [`GetAuxiliaryRegionElementsCount`](#getauxiliaryregionelementscount) | Gets the number of auxiliary region elements. |
| [`GetAuxiliaryRegionElement`](#getauxiliaryregionelement) | Gets the auxiliary region element at the specified index. |

### GetCount

Gets the number of localized text lines in the unit.

```csharp
int GetCount()
```

**Return value**

Returns the number of localized text lines in the unit.

### GetLocalizedTextLine

Gets a specific localized text line element.

```csharp
LocalizedTextLineElement GetLocalizedTextLine(int index)
```

**Parameters**

`[in] index` The index of the localized text line element to retrieve.

**Return value**

Returns the localized text line element at the specified index.

**See Also**

[LocalizedTextLineElement]({{ site.dlr_dotnet_api }}localized-text-line-element.html)

### GetLocalizedTextLines

Gets all localized text line elements.

```csharp
LocalizedTextLineElement[] GetLocalizedTextLines()
```

**Return value**

Returns all the localized text line elements.

**See Also**

[LocalizedTextLineElement]({{ site.dlr_dotnet_api }}localized-text-line-element.html)

### RemoveAllLocalizedTextLines

Removes all localized text lines.

```csharp
void RemoveAllLocalizedTextLines()
```

### RemoveLocalizedTextLine

Removes the localized text line at the specified index.

```csharp
void RemoveLocalizedTextLine(int index)
```

**Parameters**

`[in] index` The index of the localized text line to remove.

### AddLocalizedTextLine

Adds a localized text line.

```csharp
void AddLocalizedTextLine(LocalizedTextLineElement localizedTextLine, double[] matrixToOriginalImage = null)
```

**Parameters**

`[in] localizedTextLine` The localized text line element to add.

`[in] matrixToOriginalImage` The matrix to original image.

**See Also**

[LocalizedTextLineElement]({{ site.dlr_dotnet_api }}localized-text-line-element.html)

### SetLocalizedTextLine

Sets the localized text line at the specified index.

```csharp
void SetLocalizedTextLine(int index, LocalizedTextLineElement localizedTextLine, double[] matrixToOriginalImage = null)
```

**Parameters**

`[in] index` The index of the localized text line to set.

`[in] localizedTextLine` The localized text line element to set.

`[in] matrixToOriginalImage` The matrix to original image.

**See Also**

[LocalizedTextLineElement]({{ site.dlr_dotnet_api }}localized-text-line-element.html)

### GetAuxiliaryRegionElements

Gets all auxiliary region elements.

```csharp
AuxiliaryRegionElement[] GetAuxiliaryRegionElements()
```

**Return value**

Returns an array of `AuxiliaryRegionElement` objects.

**See Also**

[AuxiliaryRegionElement]({{ site.dcvb_dotnet_api }}core/intermediate-results/auxiliary-region-element.html)

**Remarks**

Introduced in Dynamsoft Capture Vision version 3.4.1000.

### SetAuxiliaryRegionElement

Sets or replaces the auxiliary region element at the specified index.

```csharp
int SetAuxiliaryRegionElement(int index, AuxiliaryRegionElement auxiliaryRegionElement, double[] matrixToOriginalImage = null)
```

**Parameters**

`[in] index` The zero-based index where the element should be set.

`[in] auxiliaryRegionElement` The auxiliary region element to set.

`[in] matrixToOriginalImage` The transformation matrix from the current image to the original image.

**Return value**

Returns 0 if successful, otherwise returns a negative value.

**See Also**

[AuxiliaryRegionElement]({{ site.dcvb_dotnet_api }}core/intermediate-results/auxiliary-region-element.html)

**Remarks**

Introduced in Dynamsoft Capture Vision version 3.4.1000.

### AddAuxiliaryRegionElement

Adds a new auxiliary region element to this unit.

```csharp
int AddAuxiliaryRegionElement(AuxiliaryRegionElement auxiliaryRegionElement, double[] matrixToOriginalImage = null)
```

**Parameters**

`[in] auxiliaryRegionElement` The auxiliary region element to add.

`[in] matrixToOriginalImage` The transformation matrix from the current image to the original image.

**Return value**

Returns 0 if successful, otherwise returns a negative value.

**See Also**

[AuxiliaryRegionElement]({{ site.dcvb_dotnet_api }}core/intermediate-results/auxiliary-region-element.html)

**Remarks**

Introduced in Dynamsoft Capture Vision version 3.4.1000.

### RemoveAuxiliaryRegionElement

Removes the auxiliary region element at the specified index.

```csharp
int RemoveAuxiliaryRegionElement(int index)
```

**Parameters**

`[in] index` The zero-based index of the auxiliary region element to remove.

**Return value**

Returns 0 if successful, otherwise returns a negative value.

**Remarks**

Introduced in Dynamsoft Capture Vision version 3.4.1000.

### RemoveAllAuxiliaryRegionElements

Removes all auxiliary region elements from this unit.

```csharp
void RemoveAllAuxiliaryRegionElements()
```

**Remarks**

Introduced in Dynamsoft Capture Vision version 3.4.1000.

### Clone

Creates a copy of the intermediate result unit.

```csharp
LocalizedTextLinesUnit Clone()
```

**Return Value**

Returns a copy of the intermediate result unit.

### Count

Gets the number of localized text lines in the collection.

```csharp
int Count { get; }
```

### This

Gets the localized text line at the specified index.

```csharp
LocalizedTextLineElement this[int index] { get; }
```

**Parameters**

`[in] index` The index of the localized text line.

**Return Value**

Returns the `LocalizedTextLineElement` object at the specified index.

### GetAuxiliaryRegionElementsCount

Gets the number of auxiliary region elements.

```csharp
int GetAuxiliaryRegionElementsCount()
```

**Return Value**

Returns the number of auxiliary region elements.

### GetAuxiliaryRegionElement

Gets the auxiliary region element at the specified index.

```csharp
AuxiliaryRegionElement GetAuxiliaryRegionElement(int index)
```

**Parameters**

`[in] index` The index of the auxiliary region element.

**Return Value**

Returns the `AuxiliaryRegionElement` object at the specified index.
