<div align="center">
  <img src="web/public/favicon.svg" alt="" width="64" height="64">
  <h1>OpenLookup</h1>
  <p><strong>See what public records reveal about a domain.</strong></p>
  <p>
    <a href="#what-you-can-look-up">Features</a> ·
    <a href="#quick-start">Quick start</a> ·
    <a href="#api">API</a> ·
    <a href="#deployment">Deployment</a>
  </p>
</div>

OpenLookup is a self-hosted domain lookup tool. Enter a domain to see where it resolves, how it handles email, and which hostnames appear in public certificates. OpenLookup queries DNS resolvers and public data providers without connecting to the target host.

Results stream in as each provider responds. You can refresh an individual section while keeping the rest of the results on screen. Share the lookup by copying the browser URL.

## What you can look up

| Section | What it shows | Source |
| --- | --- | --- |
| DNS records | A, AAAA, MX, NS, TXT, CNAME, and CAA records with TTLs | Recursive DNS resolver |
| DNSSEC | DNSKEY validation status | Cloudflare DNS over HTTPS |
| Email security | Published SPF, DMARC, MTA-STS, and TLS reporting policies | DNS TXT records |
| Registration | Registrar, nameservers, status flags, and registration dates | Registry RDAP via IANA bootstrap |
| Subdomains | Hostnames observed in public certificates | Cert Spotter |
| Infrastructure | Public IP addresses, network prefixes, and autonomous system numbers | DNS and Team Cymru |
| Exposure | Previously observed ports, software, and inferred CVEs for up to ten public IPs | Shodan InternetDB |
| WebTrustScore | Provider-reported score, signals, and report link when available | WebTrustScore |

Certificate data reflects the hostnames the provider has observed. Exposure data can lag behind infrastructure changes, and inferred CVEs need independent verification.

## Quick start

You’ll need Python 3.12 or newer, a Node.js release supported by ESLint (22.13+ on the 22.x line or 24+), and npm.

**1. Start the API** in a terminal at the repository root.

```sh
cd api
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --no-access-log
```

**2. Start the web app** in a second terminal at the repository root.

```sh
cd web
npm ci
npm run dev
```

**3. Look up a domain.** Open the URL printed by Vite (usually [localhost:5173](http://localhost:5173)) and try `example.com`. Vite forwards `/api` requests to port 8000. The API needs outbound access to its data providers. The Cert Spotter API key is optional.

## API

| Request | Response |
| --- | --- |
| `GET /api/v1/domain/{name}` | All sections in one JSON response |
| `GET /api/v1/domain/{name}/stream` | A server-sent event for each completed section, followed by a `done` event |
| `GET /api/v1/domain/{name}/sections/{section}` | A fresh result for one section |
| `GET /api/health` | API health status |

For example, fetch just the DNS records for `example.com`.

```sh
curl http://localhost:8000/api/v1/domain/example.com/sections/dns
```

Each section includes its source, fetch time, status, and whether the lookup can be retried. With the API running locally, you can try requests in [Swagger UI](http://localhost:8000/docs). See the [API guide](api/README.md) for cache settings, provider terms, and diagnostics.

## Deployment

GitHub Actions builds and publishes separate ARM64 images to GitHub Container Registry (GHCR). Helm defines the Kubernetes workloads and services, and Cloudflare Tunnel provides public access using an outbound connection from the cluster.

### Build and release

```mermaid
flowchart LR
    Main["Commit on main"] --> Checks["App checks and Helm validation"]
    Main --> Scan["Trivy filesystem scan"]
    Checks --> Build["QEMU and Docker Buildx<br/>Build frontend and backend for ARM64"]
    Build --> Registry["Push both images to GHCR<br/>main-&lt;short SHA&gt;"]
    Registry --> Values["Commit both image tags<br/>to charts/values.yaml"]
    Values -->|Apply chart to cluster| K8s["Kubernetes"]
```

The workflow runs backend lint, format, and unit tests, frontend lint and build, and Helm lint and template rendering. Trivy scans the repository for dependency vulnerabilities and secrets in a parallel job. The image-publishing job depends on the app and Helm checks. Publishing ends with a chart tag commit. Applying the chart to the cluster is a separate step. [GitHub Actions workflow](.github/workflows/CI.yaml)

### Request path

```mermaid
flowchart LR
    Browser["Browser"] -->|HTTPS| Edge["Cloudflare"]
    subgraph Cluster["Kubernetes cluster"]
        Tunnel["cloudflared"]
        Web["openlookup-web :80<br/>Nginx serves Vue"]
        API["openlookup-api :8000<br/>FastAPI"]
        Tunnel --> Web
        Web -->|/api| API
    end
    Edge -->|Cloudflare Tunnel| Tunnel
    API --> Providers["DNS resolvers and public data providers"]
```

Nginx disables buffering for API traffic so server-sent events reach the browser as each lookup section finishes. The chart configures HTTP readiness and liveness probes and resource requests and limits. Each API process caches successful lookups in memory. [Helm chart](charts/) · [Nginx configuration](web/nginx.conf.template)

### Deploy with Helm

Use an ARM64 Kubernetes cluster with access to the published GHCR images. The default image tags are in [`charts/values.yaml`](charts/values.yaml).

For the default Cloudflare Tunnel deployment, point the tunnel's public hostname at `http://openlookup-web:80`. Create the `openlookup` namespace and add a Kubernetes Secret named `cloudflared-token` with a `token` key in that namespace. Then apply the chart from the repository root.

```sh
helm upgrade --install openlookup ./charts --namespace openlookup
kubectl get deployments,pods,services --namespace openlookup
```

To use your own ingress or test privately, install with `--set cloudflared.enabled=false`. Add `--create-namespace` if the namespace does not exist yet. For a private smoke test, forward the frontend Service and check the API through Nginx.

```sh
kubectl port-forward --namespace openlookup svc/openlookup-web 8080:80
# In a second terminal
curl --fail http://localhost:8080/api/health
```

## Development

Run the backend checks from `api/` with the virtual environment active.

```sh
ruff check .
ruff format --check .
python -m unittest discover -s tests
```

Run the frontend checks from `web/`.

```sh
npm run lint
npm run build
```

Bug reports and pull requests are welcome. Include steps to reproduce the problem and the checks you ran.

## License

This repository currently has no license file.
