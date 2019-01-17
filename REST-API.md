## Usage

<h4>Get (with curl or web browser)</h4>
					<p>Getting file/directory tag info is done with the GET method.<br />
					<p>Curl example:<br />
					<code>curl -X GET http://localhost:8000/api.php/indexname/endpoint</code></p>
<p>List all diskover indices with stats for each:<br />
					<code>GET http://localhost:8000/api.php/list</code></p>
<p>Search index using ES query syntax:<br />
<code>GET http://localhost:8000/api.php/diskover-2018.01.17/search?query=extension:png%20AND%20_type:file%20AND%20filesize:>1048576</code></p>
                    <p>List all files with no tag (untagged):<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tags?tag=&type=file</code></p>
                    <p>List all directories with no tag (untagged) and no custom tag:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tags?tag=&tag_custom=&type=directory</code></p>
					<p>List files with custom tag "version 1":<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tags?tag_custom=version%201&type=file</code></p>
                    <p>List directories with custom tag "version 1":<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tags?tag_custom=version%201&type=directory</code></p>
                    <p>List files/directories (all items) with custom tag "version 1":<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tags?tag_custom=version%201</code></p>
					<p>List files tagged archive:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tags?tag=archive&type=file</code></p>
                    <p>List directories tagged delete:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tags?tag=delete&type=directory</code></p>
					<p>List total size (in bytes) of files for each tag:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tagsize?type=file</code></p>
					<p>List total size (in bytes) of files tagged delete:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tagsize?tag=delete&type=file</code></p>
					<p>List total size (in bytes) of files with custom tag "version 1":<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tagsize?tag_custom=version%201&type=file</code></p>
					<p>List total number of files for each tag:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tagcount?type=file</code></p>
					<p>List total number of files tagged delete:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tagcount?tag=delete&type=file</code></p>
					<p>List total number of files with custom tag "version 1":<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tagcount?tag_custom=version+1&type=file</code></p>
                    <p>List total number of files tagged keep and custom tag "version 1":<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/tagcount?tag=keep&tag_custom=version+1&type=file</code></p>
					<p>List all duplicate files:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/dupes</code></p>
					<p>List total file size of duplicate files:<br />
					<code>GET http://localhost:8000/api.php/diskover-2018.01.17/dupessize</code></p>
					<br>
					<h4>Update (with JSON object)</h4>
					<p>Updating file/directory tags is done with the PUT method. You can send a JSON object in the body. The call returns the number of items affected.<br />
					<p>Curl example:<br />
					<code>curl -X PUT http://localhost:8000/api.php/index/endpoint -d {}</code></p>
					<p>Tag files delete:<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagfile</code></p>
					<code>{"tag": "delete", "files": ["/Users/shirosai/file1.png", "/Users/shirosai/file2.png"]}</code></p>
                    <p>Tag files delete and custom tag "version 1":<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagfile</code></p>
					<code>{"tag": "delete", "tag_custom": "version 1", "files": ["/Users/shirosai/file1.png", "/Users/shirosai/file2.png"]}</code></p>
					<p>Tag directory archive (non-recursive):<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagdir</code></p>
					<code>{"tag": "archive", "path_parent": "/Users/shirosai/Downloads"}</code></p>
					<p>Tag directory and all files in directory with custom tag "version 1" (non-recursive):<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagdir</code></p>
					<code>{"tag_custom": "version 1", "path_parent": "/Users/shirosai/Downloads", "tagfiles": "true"}</code></p>
                    <p>Tag directory and all sub dirs (no files) with custom tag "version 1" (recursive):<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagdir</code></p>
					<code>{"tag_custom": "version 1", "path_parent": "/Users/shirosai/Downloads", "recursive": "true"}</code></p>
                    <p>Tag directory and all items (files/directories) in directory and all sub dirs with custom tag "version 1" (recursive):<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagdir</code></p>
					<code>{"tag_custom": "version 1", "path_parent": "/Users/shirosai/Downloads", "recursive": "true", "files": "true"}</code></p>
                    <p>Remove tag from directory and all files in directory (non-recursive):<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagdir</code></p>
					<code>{"tag": "", "path_parent": "/Users/shirosai/Downloads", "tagfiles": "true"}</code></p>
                    <p>Remove tag_custom from directory and all files in directory (non-recursive):<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagdir</code></p>
					<code>{"tag_custom": "", "path_parent": "/Users/shirosai/Downloads", "tagfiles": "true"}</code></p>
                    <p>Remove tag and tag_custom from directory and all items (files/directories) in directory and all sub dirs (recursive):<br />
					<code>PUT http://localhost:8000/api.php/diskover-2018.01.17/tagdir</code></p>
					<code>{"tag": "", "tag_custom": "", "path_parent": "/Users/shirosai/Downloads", "recursive": "true"}</code></p>