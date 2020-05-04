***diskover-web enterprise only**

To display thumbnails in search results and file view info pages you have to set up a symlink to the rootdir in the diskover-web public directory.

Example if your index rootdir is /mnt/stor1:

```sh
$ cd /var/www/diskover-web/public
$ mkdir mnt
$ cd mnt
$ ln -s /mnt/stor1 .
```