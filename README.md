# GPU Monitoring (DCGM + Prometheus + Grafana)

Stack de monitoramento de GPU no servidor usando:

- **NVIDIA DCGM Exporter** para expor metricas da GPU
- **Prometheus** para coletar e armazenar séries temporais
- **Grafana** para visualização e dashboards

## Arquitetura

Fluxo:

1. `dcgm-exporter` exp1ore métricas em `:9400/metrics`
2. `prometheus` faz scrape do exporter e do próprio Prometheus
3. `grafana` consulta o Prometheus como datasource para montar dashboards

Portas (modo host):

- **DCGM Exporter:** `9400`
- **Prometheus:** `9090`
- **Grafana:** `3000`

> Obs: os containers rodam com `network_mode: host` (ver [podman-compose.yml](podman-compose.yml)).

## Config (YAML)

- [podman-compose.yml](podman-compose.yml): define os serviços, volumes persistentes e o secret da senha do admin do Grafana.
- [prometheus.yml](prometheus.yml): jobs de scrape (GPU/DCGM, Prometheus e Grafana).

## Pré-requisitos

- Podman + `podman-compose`
- NVIDIA driver + GPU view host
- (Recomendado) DCGM/NVML funcionando no host

## Setup rápido

1) Crie o secret da senha do Grafana:

```bash
mkdir -p secrets
openssl rand -base64 32 > secrets/grafana_admin_password.txt
chmod 600 secrets/grafana_admin_password.txt
```

2) Suba os serviços:

```bash
podman-compose -f podman-compose.yml up -d
```

3) Verifique status:

```bash
podman ps
```

## Acesso

- Grafana: `http://<host>:3000` (usuario `admin`, senha do arquivo `secrets/grafana_admin_password.txt`)
- Prometheus: `http://<host>:9090`

Se estiver acessando via SSH, use port-forward:

```bash
ssh -L 3000:localhost:3000 -L 9090:localhost:9090 <usuario>@<host>
```

## Dashboards

Dashboards prontos para DCGM no catalogo oficial do Grafana:

- https://grafana.com/grafana/dashboards/?search=DCGM

Exemplos (screenshots deste repositório):

![Dashboard 01](dashboard/dash1.png)
![Dashboard 02](dashboard/dash2.png)
![Dashboard 03](dashboard/dash3.png)

## Notas

- Os dados persistem em volumes (`prometheus-data` e `grafana-data`).
- O Prometheus usa o arquivo [prometheus.yml](prometheus.yml) montado como read-only.

## Autor / Manutenção

- **Adson Nogueira Alves** — contato: adson.nogueira@fit-tecnologia.org.br

## Licença

Este projeto é licenciado sob a licença **MIT** — veja o arquivo [LICENSE](LICENSE).