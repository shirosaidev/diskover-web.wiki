## Usage

### List

List files with custom tag “version 1”.

`GET http://localhost:8000/api.php/tagfiles?custom=version%201`

List files tagged archive.

`GET http://localhost:8000/api.php/tagfiles?archive`

List total file size for tags.

`GET http://localhost:8000/api.php/tagsizes`

List total file size for tag.

`GET http://localhost:8000/api.php/tagsize?delete`

List tag size for custom tag “version 1”.

`GET http://localhost:8000/api.php/tagsize?custom=version%201`

List total number of files for tags.

`GET http://localhost:8000/api.php/tagcounts`

List total number of files for tag delete.

`GET http://localhost:8000/api.php/tagcount?delete`

List total number of files for custom tag “version 1”.

`GET http://localhost:8000/api.php/tagcount?custom=version+1`

List all duplicate files.

`GET http://localhost:8000/api.php/dupes`

List total file size of duplicate files.

`GET http://localhost:8000/api.php/dupessize`


### Update (with JSON object)
Updating file tags is done with the PUT method. You can send a JSON object in the body. The call returns the number of files affected.

Tag files delete.

`PUT http://localhost:8000/api.php/tagfiles`

`{"tag": "delete", "files": [“/Users/shirosai/file1.png", “/Users/shirosai/file2.png"]}`

Tag all files in directory archive.

`PUT http://localhost:8000/api.php/tagdir`

`{"tag": "archive", "path_parent": "/Users/shirosai/Downloads"}`

Tag all files in directory with custom tag “version 1”.

`PUT http://localhost:8000/api.php/tagdir`

`{"tag_custom”: “version 1“, "path_parent": "/Users/shirosai/Downloads"}`