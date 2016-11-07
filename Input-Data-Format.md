# ZIP archive file
The file that contains 10-20 btach files (see their format below) zipped

**Filename format**: `batch_archive_daily-<YYYY-MM-DD>.zip`


# XML batch file
**Filename format**: `batch-<YYYY-MM-DD>.XML`

**Contents format**:

```xml
<batch id=N >
    <item id=N createdAt=DATETIME modifiedAt=DATETIME ><payload>...</payload></item>
    ...
</batch>
```
where
* **N** - value of `Long` type
* **DATETYPE** - value of `DateTime` type

# JSON format
Can be got by transformation of `<item/>` xml-node:

```php
$data = json_decode(json_encode(new \SimpleXMLElement($reader->readOuterXml())), true);
```
where `$reader` is an `XMLReader` object