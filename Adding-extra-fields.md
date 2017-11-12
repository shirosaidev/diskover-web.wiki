If you want to display extra fields (created from diskover plugins) from ES in the search results table, edit EXTRA_FIELDS in diskover-web config in src/diskover/Constants.php:

```
// additional custom ES fields to display in search results
const EXTRA_FIELDS = "";  // ['md5_checksum' => 'MD5 Checksum']
```
