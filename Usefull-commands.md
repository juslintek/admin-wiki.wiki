1. Rebuild user, while enabling usable permissions and rebooting related services to make sure all is fine.
```bash
v-rebuild-web-domains admin RESTART
chmod 755 /home/admin/web/
chmod 755 /home/admin/web/*/
chmod 755 /home/admin/web/*/public_html
service nginx restart
service php-fpm restart
service vesta restart

```

2. Gets wordpress users list from /home/user/ type of dir tree
```
for dir in $(ls -lrt -d -1 /home/*/web/*/public_html | rev |cut -d' ' -f1 | rev); do sudo -u $(echo $dir | cut -d'/' -f3) -i $(which wp) user list --path=$dir; done;
```

```
for dir in $(find /home/ -type d -name "public_html" -print); do sudo -u $(echo $dir | cut -d'/' -f3) -i $(which wp) user list --path=$dir; done;
```
