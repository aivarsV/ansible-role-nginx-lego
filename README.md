Ansible role Nginx Lego
=========

My take on managing SSL certificates with Ansible

Role Variables
--------------

Following list of variables should be set
```
nginx_lego_acme_email: "some@somewhere.com"
nginx_lego_sites:
  - name: example.com
    params:
      root: /var/www/example
      index: index.html
      error_page:
        404: /404.html
        405: /405.html
      locations:
      - uri: /
        location: "try_files $uri $uri/ =404"
  - name: some.example.com
    params:
      locations:
        - uri: /
          location: "return 302 https://example.com$uri"
```

For other variables, look at `defaults/main.yml` file.

License
-------

BSD
