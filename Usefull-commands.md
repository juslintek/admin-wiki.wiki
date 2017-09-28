1. Rebuild user, while enabling usable permissions and rebooting related services to make sure all is fine.
```bash
v-rebuild-web-domains admin RESTART
chmod 755 /home/admin/web/; chmod 755 /home/admin/web/*/; chmod 755 /home/admin/web/*/public_html
service nginx restart
service php-fpm restart
service vesta restart

```