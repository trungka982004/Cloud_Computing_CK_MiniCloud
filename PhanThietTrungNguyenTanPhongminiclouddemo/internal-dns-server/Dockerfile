FROM internetsystemsconsortium/bind9:9.18
RUN cat > /etc/bind/named.conf.options <<'E_OPT'
options { 
    directory "/var/cache/bind"; 
    allow-query { any; }; 
    recursion yes; 
};
E_OPT
RUN cat > /etc/bind/named.conf.local <<'E_LOCAL'
zone "cloud.local" IN { 
    type master; 
    file "/etc/bind/db.cloud.local"; 
};
E_LOCAL
# Bước 3: Tạo file db.cloud.local từ đầu (bao gồm cả mở rộng)
RUN cat > /etc/bind/db.cloud.local <<'E_DB'
$TTL 1H
@ IN SOA ns.cloud.local. admin.cloud.local. (1 1H 15M 1W 1H)
  IN NS ns.cloud.local.
ns IN A 127.0.0.1
web-frontend-server IN A 10.10.10.10

; --- YEU CAU MO RONG 6 ---
app-backend.cloud.local. IN A 10.10.10.20
minio.cloud.local.       IN A 10.10.10.30
keycloak.cloud.local.    IN A 10.10.10.40
E_DB
RUN chmod 644 /etc/bind/named.conf.options \
    && chmod 644 /etc/bind/named.conf.local \
    && chmod 644 /etc/bind/db.cloud.local
