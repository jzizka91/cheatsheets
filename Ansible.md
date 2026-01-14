## Let's encrypt setup

```yml
vars:
    letsencrypt_email: "<example@example.com>"
    cloudflare_dns_zone_api_token: "{{ <secret_value> }}"

- name: Create nginx SSL directory
  file:
    path: /etc/nginx/ssl
    state: directory
    mode: "0755"

- name: Install acme.sh
  shell: |
    curl https://get.acme.sh | sh -s email="{{ letsencrypt_email }}"
  args:
    creates: "/root/.acme.sh/acme.sh"

- name: Issue Let's Encrypt cert via Cloudflare DNS-01
  command: >
    /root/.acme.sh/acme.sh --issue
      --dns dns_cf
      -d {{ ansible_host }}
      --keylength ec-256
  environment:
    CF_Token: "{{ cloudflare_dns_zone_api_token }}"
  args:
    creates: "/root/.acme.sh/{{ ansible_host }}_ecc"

- name: Install certificate for nginx
  command: >
    /root/.acme.sh/acme.sh --install-cert -d {{ ansible_host }}
      --key-file       /etc/nginx/ssl/{{ ansible_host }}.key
      --fullchain-file /etc/nginx/ssl/{{ ansible_host }}.crt
  args:
    creates: "/etc/nginx/ssl/{{ ansible_host }}.crt"
```
