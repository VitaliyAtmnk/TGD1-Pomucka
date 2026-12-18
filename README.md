# TGD1 – studijní portál

### URL hostované aplikace: **[TGD1 - Portal](https://grafy.dargr.eu/)**

Webová aplikace pro studium předmětu **KMA/TGD1 – Teorie grafů, diskrétní optimalizace a výpočetní složitost 1** (ZČU).

* **Slovník** všech definic, vět, tvrzení a algoritmů s vyhledáváním bez diakritiky a informací, ke které kapitole patří.
* **Důkazy** u všech vět, s rozpisem struktury důkazu a intuicí.
* **Ilustrace pojmů a důkazů** (128 u 116 položek): krokované ukázky na malých grafech, u kterých aplikace živě
  kontroluje vlastnost (acyklický, silně souvislý, nezávislá množina, jádro, obarvení…) a ukazuje svědka.
  Režim „Vyzkoušej sám“ dovolí graf nebo výběr upravovat. Formát viz `content/SCHEMA.md`.
* **Interaktivní vizualizace** 19 algoritmů s krokováním, pseudokódem a editorem grafů: minimální kostra, Dijkstra,
  eulerovský tah, kvazikomponenty, kritická cesta, maximální tok, Floyd, rozložitelnost matice, párování v bigrafu,
  BFS/DFS, bloky a artikulace, backtracking pro hamiltonovskou kružnici, uzávěr grafu, nezávislé množiny, jádro,
  barvení, 2-SAT, redukce 3-SAT → IND a FPT vrcholové pokrytí.
* Vzhled „papír“ (světlý) a „tabule“ (tmavý), písma hostovaná lokálně (žádné požadavky na Google Fonts).
* **Opakování podle kapitol**: kartičky s rozloženým opakováním (SM-2), kvízy, skládání důkazů.
* **Generované příklady** (max. tok, Floyd, kostra, Dijkstra, kritická cesta, rozložitelnost matice, α(G), χ(G), 2-SAT)
  s automatickou kontrolou a řešením.
* **Příprava na ústní zkoušku**: 20 otázek s osnovou, algoritmy a složitostmi, losování a sebehodnocení.
* **Účty a sledování pokroku** po kapitolách.

## Architektura

```
FrontEnd/   React 18 + TypeScript + Vite + Tailwind 4, KaTeX; nginx v produkci (servíruje SPA a proxy /api)
Backend/    Python 3.12 + FastAPI + SQLAlchemy; JWT autentizace; generátory příkladů (networkx)
Database/   PostgreSQL 16 (uživatelé, stav kartiček, pokusy, uložené grafy)
content/    studijní obsah v YAML (Markdown + KaTeX) – viz content/SCHEMA.md
k8s/        Kubernetes manifesty pro minikube (Kustomize) – viz sekce Minikube
```

Obsah je verzovaný v repozitáři, backend ho při startu načte a zvaliduje. Databáze obsahuje jen uživatelská data.

## Lokální spuštění (Docker)

```bash
cp .env.example .env        # a změň hesla / JWT_SECRET
docker compose up -d --build
```

Aplikace poběží na <http://localhost:8080>. API dokumentace (Swagger) je na <http://localhost:8080/api/docs>
(přes nginx) – resp. přímo na backendu.

Testy backendu + striktní validace obsahu:

```bash
docker compose --profile test run --rm backend-test
```

## Minikube

Stejné tři služby jako v `docker-compose.yml` lze spustit v lokálním Kubernetes clusteru [minikube](https://minikube.sigs.k8s.io/).
Konfigurace je v adresáři `k8s/` (Kustomize). 

| docker-compose            | Kubernetes (`k8s/`)                                                        |
|---------------------------|----------------------------------------------------------------------------|
| `database` + svazek `db-data` | `StatefulSet` + `Service database` + `PersistentVolumeClaim` (1 Gi)    |
| `backend`                 | `Deployment` (2 repliky) + `Service backend:8000`, sondy na `/api/health`   |
| `frontend` (nginx)        | `Deployment` (2 repliky) + `Service frontend` typu `NodePort` (30080)       |
| `depends_on: healthy`     | init kontejner `wait-for-database` + readiness sondy                       |
| `.env`                    | `ConfigMap tgd1-config` + `Secret tgd1-secrets` (z `k8s/secrets.env`)       |

Vše běží v namespace `tgd1`.

### Požadavky

* Docker (Docker Desktop, nebo Docker Engine ve WSL 2 / Linuxu),
* [minikube](https://minikube.sigs.k8s.io/docs/start/) a `kubectl`. Místo samostatného `kubectl` lze
  použít `minikube kubectl --`.

### 1. Spuštění clusteru

```bash
minikube start --driver=docker --cpus=2 --memory=4096
```

### 2. Sestavení obrazů a nahrání do minikube

Compose pojmenuje obrazy `tgd1-database`, `tgd1-backend` a `tgd1-frontend`. Manifesty je používají
s `imagePullPolicy: Never`, takže se nestahují z žádného registru.

```bash
docker compose build database backend frontend
```

```bash
minikube image load tgd1-database:latest
```

```bash
minikube image load tgd1-backend:latest
```

```bash
minikube image load tgd1-frontend:latest
```

Pokud minikube běží s container runtime `docker`, jde to i bez `image load`. Stačí nasměrovat Docker CLI do minikube
přes `eval $(minikube docker-env)` (PowerShell:
`& minikube -p minikube docker-env --shell powershell | Invoke-Expression`) a pak spustit `docker compose build`.

### 3. Tajné hodnoty

```bash
cp k8s/secrets.env.example k8s/secrets.env
```

V `k8s/secrets.env` nastav `POSTGRES_PASSWORD` a `JWT_SECRET`. Soubor je v `.gitignore`.
Heslo se vkládá do `DATABASE_URL`, proto používej jen znaky bezpečné pro URL, například `openssl rand -hex 24`.
V PowerShellu lze vygenerovat hex řetězec takto:
`-join (1..48 | % { '{0:x}' -f (Get-Random -Max 16) })`.

### 4. Nasazení

```bash
kubectl apply -k k8s
```

```bash
kubectl -n tgd1 get pods --watch
```

Po chvíli jsou všechny pody `Running` a `READY 1/1`. Backend při startu sám vytvoří tabulky v databázi.

### 5. Otevření aplikace

Nejjednodušší je přesměrovat port. Aplikace pak poběží na <http://localhost:8080>, API dokumentace na
<http://localhost:8080/api/docs>:

```bash
kubectl -n tgd1 port-forward svc/frontend 8080:80
```

Druhá možnost je přes NodePort službu. Minikube vypíše URL a s driverem `docker` na Windows nebo macOS musí terminál
zůstat otevřený:

```bash
minikube service frontend -n tgd1 --url
```

Volitelně přes Ingress na adrese `http://tgd1.local`:

```bash
minikube addons enable ingress
```

```bash
kubectl apply -f k8s/optional/ingress.yaml
```

Pak do `hosts` přidej řádek `<IP> tgd1.local`. IP vypíše `minikube ip`. S driverem `docker` na Windows nebo macOS
použij `127.0.0.1` a spusť `minikube tunnel`.

### Poznámky k Docker Engine ve WSL 2 (bez Docker Desktopu)

* **Bez pluginu `docker compose`.** Balík `docker.io` z Ubuntu ho neobsahuje. Obrazy sestavte přímo, se stejnými názvy, jaké dává compose:
  ```bash
  docker build -t tgd1-database:latest Database
  docker build -t tgd1-backend:latest -f Backend/dockerfile --target runtime .
  docker build -t tgd1-frontend:latest FrontEnd
  ```

  > Tento způsob je již depricated, v příští verzi semestrální práce to opravím, pokud bude potřeba. V.A.

  Pokud `pip` nebo `npm` při buildu hlásí `Temporary failure in name resolution`, přidejte `--network host`.

* **Uzel zůstává `NotReady`.** Pokud `kubectl -n kube-system get pods` ukazuje `kindnet` v `ImagePullBackOff`,
  minikube kontejner kvůli DNS tunelování WSL neumí stahovat obrazy. Stáhnete obraz sítě na hostiteli a nahrajte ho
  do minikube:
  ```bash
  IMG=$(kubectl -n kube-system get ds kindnet -o jsonpath='{.spec.template.spec.containers[0].image}')
  docker pull "$IMG" && minikube image load "$IMG"
  kubectl -n kube-system delete pod -l app=kindnet
  ```

### Odstranění

`kubectl delete -k k8s` smaže namespace `tgd1` včetně svazku databáze, tedy i uživatelská data.

## Vývoj bez Dockeru

```bash
# databáze
docker compose up -d database      # nebo vlastní PostgreSQL

# backend (Python 3.12)
cd Backend
pip install -r requirements-dev.txt
DATABASE_URL=postgresql+psycopg://tgd:tgd@localhost:5432/tgd uvicorn app.main:app --reload
pytest

# frontend
cd FrontEnd
npm install
npm run dev        # http://localhost:5173, /api je proxováno na :8000
npm test           # testy algoritmů vizualizací
```

## Úpravy obsahu

1. Upravte YAML v `content/chapters/` (formát popisuje [content/SCHEMA.md](content/SCHEMA.md)).
2. Ověř: `docker compose --profile test run --rm backend-test` (nebo `python -m app.content.validate ../content`).
3. Pošli pull request.

Položky označené `supplemented: true` (v aplikaci štítek *doplněno*) nepocházejí z materiálů předmětu
(skripta a folie Z. Ryjáčka), ale ze standardní literatury – např. kapitola o FPT algoritmech.

## Autorství obsahu

Obsah vychází z pracovních textů přednášek *KMA/TGD1 – Teorie grafů a diskrétní optimalizace 1* a folií
Z. Ryjáčka (KMA FAV ZČU). Definice a věty zachovávají číslování skript kvůli orientaci, doprovodné texty, intuice
a důkazy jsou přeformulované. Jde o neoficiální studijní pomůcku.
