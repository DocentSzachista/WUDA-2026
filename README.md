# WUDA-2026

Aplikacja ankiet (Django „polls”) przygotowana do uruchamiania w warunkach produkcyjnych.

## Etap 1 – CI/CD i Docker

### Co zmieniliśmy w aplikacji
| Było (narzędzia deweloperskie) | Jest (produkcja) |
|---|---|
| `manage.py runserver` | **Gunicorn** – produkcyjny serwer WSGI |
| SQLite | **PostgreSQL** (SQLite tylko jako fallback lokalny, gdy brak `POSTGRES_HOST`) |
| Pliki statyczne serwowane przez Django w trybie DEBUG | **WhiteNoise** + `collectstatic` w trakcie budowy obrazu |
| `SECRET_KEY` i `DEBUG=True` wpisane w kod | Konfiguracja przez **zmienne środowiskowe** (`DEBUG` domyślnie wyłączony) |
| Django 2.0 | Django 5.2 LTS (poprawione przestarzałe API w testach) |

### Potok CI/CD (GitHub Actions)
```mermaid
flowchart LR
    A[push / PR] --> B[Lint - ruff]
    B --> C["Testy na PostgreSQL"]
    C --> S["Snyk Security Scan"]
    S --> D[Build obrazu Docker]
    D -->|tylko master / tag| E[(GHCR)]
```
Obraz: `ghcr.io/mateusznowacki/wuda-2026` (tagi `latest`, `sha-<commit>`, `vX.Y.Z`).

### Uruchomienie lokalne
```bash
cp .env.example .env              # opcjonalnie, uzupełnij wartości
docker compose up -d --build      # aplikacja + PostgreSQL
# http://localhost:8000/polls/
docker compose exec web python manage.py createsuperuser
```

### Zmienne środowiskowe
| Zmienna | Opis |
|---|---|
| `DJANGO_SECRET_KEY` | Klucz kryptograficzny (wymagany gdy `DEBUG` wyłączony) |
| `DJANGO_DEBUG` | `true` tylko lokalnie, domyślnie `false` |
| `DJANGO_ALLOWED_HOSTS` | Lista domen oddzielona przecinkami |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | Zaufane originy (np. `https://polls.example.com`) |
| `POSTGRES_HOST/PORT/DB/USER/PASSWORD` | Połączenie z bazą PostgreSQL |
| `GUNICORN_WORKERS` | Liczba procesów Gunicorna (domyślnie 2) |
| `DJANGO_RUN_MIGRATIONS` | `true` – migracje przy starcie kontenera |

## Etap 2 – Helm Chart

Uruchomiliśmy lokalny klaster Kubernetes w Docker Desktop i zarządzaliśmy nim za pomocą `kubectl`. Przygotowaliśmy chart Helm aplikacji w katalogu `helm/polls`, a obraz pobraliśmy z GitHub Container Registry. Zainstalowaliśmy Ingress Controler - Traefik i wdrożyliśmy aplikację na klastrze za pomocą przygotowanego chartu.

Sprawdzenie posiadania wymaganych narzędzi:
```powershell
docker version
kubectl version --client
helm version
kubectl get nodes
```

Instalacja Ingress Controler - Traefik:

```powershell
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm upgrade --install traefik traefik/traefik --namespace traefik --create-namespace
```

### Wdrożenie
Wdrożyliśmy Helm chart `helm/polls` na klastrze Kubernetes. Uruchamia on aplikację Django i bazę PostgreSQL. Zmienne środowiskowe skonfigurowaliśmy w `values.yaml`, a trwałość danych bazy zapewnia PVC. Klucz Django i hasło do bazy umieściliśmy w Kubernetes Secret `polls-secrets` w namespace `polls`, ich wartości nie są zapisane w repozytorium. Ruch do aplikacji kieruje Ingress obsługiwany przez Traefik.

#### Jednorazowo: przygotowanie namespace i Secretu
Na nowym klastrze utwórz namespace i Secret. Zastąp przykładowe wartości własnymi; nie zapisuj ich w repozytorium. Tę część pomiń, jeśli namespace i Secret już istnieją.

```powershell
kubectl create namespace polls
kubectl create secret generic polls-secrets -n polls --from-literal=DJANGO_SECRET_KEY="WSTAW_WLASNY_KLUCZ" --from-literal=POSTGRES_PASSWORD="WSTAW_WLASNE_HASLO"
```

#### Sprawdzenie i wdrożenie
Uruchom `helm lint` po zmianach w charcie. Wdrożenie wykonaj przy pierwszej instalacji lub po zmianach:

```powershell
helm lint .\helm\polls
helm upgrade --install polls .\helm\polls --namespace polls
kubectl get pods,services,pvc,ingress -n polls
```

#### Test dostępu
W osobnym terminalu uruchom przekierowanie i zostaw je aktywne podczas testu:

```powershell
kubectl port-forward -n traefik svc/traefik 8081:80
```

Otwórz http://localhost:8081/polls/.
