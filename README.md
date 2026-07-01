# osctl — distribuzione binari

TUI per la gestione e diagnostica di cluster **OpenSearch**: health readout, allocazione
shard, ISM, RBAC, audit e azioni guidate. Binario singolo **statico (musl)**, zero dipendenze
di sistema: si copia ed esegue.

> Questo repository ospita **solo i binari di release**. Il codice sorgente è privato.

## Installazione

### Via TuxBox (consigliato)

```bash
# se non hai ancora TuxBox:
curl -fsSL https://raw.githubusercontent.com/disoardi/tuxbox/main/install.sh | sh
tbox init https://github.com/disoardi/tuxbox-registry-public

# esegui osctl (scarica il binario alla prima esecuzione)
tbox run osctl -- --env <ambiente>
```

### Download manuale

Scarica l'asset dalla [release più recente](https://github.com/disoardi/osctl-dist/releases/latest):

```bash
curl -fsSL -o osctl \
  https://github.com/disoardi/osctl-dist/releases/latest/download/osctl-linux-x86_64
chmod +x osctl
./osctl --env <ambiente>
```

## Piattaforme

| Asset | Piattaforma |
|-------|-------------|
| `osctl-linux-x86_64` | Linux x86_64 (musl, statico — qualsiasi distro) |

## Configurazione

osctl legge la configurazione da `~/.osctl/config.toml` (profili per ambiente, endpoint,
autenticazione via certificato client o password). Vedi `osctl --help`.

Parti dall'esempio commentato [`config.example.toml`](config.example.toml):

```bash
mkdir -p ~/.osctl
curl -fsSL -o ~/.osctl/config.toml \
  https://raw.githubusercontent.com/disoardi/osctl-dist/main/config.example.toml
# poi edita ~/.osctl/config.toml con endpoint, cluster_name e path dei certificati
```

Struttura minima (profilo con certificato client):

```toml
[default]
env = "systest"

[environments.systest]
name         = "SYSTEST"
endpoint     = "https://<HOST>:9200"
cluster_name = "<CLUSTER_NAME>"

[environments.systest.auth]
type = "cert"
ca   = "~/.osctl/certs/root-ca.pem"
cert = "~/.osctl/certs/admin.pem"
key  = "~/.osctl/certs/admin-key.pem"
```

## Uso

| Tasto | Azione |
|-------|--------|
| `Q` | esci |
| `R` | refresh dati dal cluster |
| `Tab` | naviga tra i pannelli |

## Licenza

MIT — vedi [LICENSE](LICENSE).
