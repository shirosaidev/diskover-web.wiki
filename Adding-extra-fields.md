If you want to display extra custom diskover index fields (created from diskover plugins) in the search results page and file info page, edit EXTRA_FIELDS in diskover-web config in src/diskover/Constants.php:

```
// additional custom ES fields to display in search results
const EXTRA_FIELDS = "";  // ['md5_checksum' => 'MD5 Checksum']
```

Format:

['es_fieldname => 'description', 'es_fieldname' => 'description']