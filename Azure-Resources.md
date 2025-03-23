Virtual machines
Create a Ubuntu VM with userdata that will install nginx server.

```yaml
#cloud-config
package_upgrade: true
packages:
  - nginx
write_files:
  - owner: www-data:www-data
    path: /var/www/html/index.html
    content: |
      <!DOCTYPE html>
      <html>
      <head>
          <title>Azure VM Host</title>
      </head>
      <body>
          <h1>Welcome to $(hostname)</h1>
          <p>NGINX configured via cloud-init</p>
      </body>
      </html>
runcmd:
  - systemctl enable nginx
  - systemctl start nginx
  - systemctl restart nginx
```