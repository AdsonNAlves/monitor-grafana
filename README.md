''
mkdir -p secrets
openssl rand -base64 32 > secrets/grafana_admin_password.txt
chmod 600 secrets/grafana_admin_password.txt
''

https://grafana.com/grafana/dashboards/?search=DCGM

ponte ssh -L 3000:localhost:3000 fit-server