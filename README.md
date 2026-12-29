# App Sorteos

Tómbola de nombres para hacer sorteos desde el teléfono y grabar la pantalla.
Dominio: `sorteos.pensolabs.com`

Es una página estática: HTML, CSS y JavaScript en un solo archivo. No tiene build, backend ni base de datos.

## Archivos

| Archivo | Qué es |
|---|---|
| `docs/index.html` | Toda la app |
| `docs/favicon.svg` | Ícono |
| `docs/CNAME` | Dominio para GitHub Pages |
| `docs/.nojekyll` | Evita que Pages procese el sitio con Jekyll |

## Probar en local

```bash
python3 -m http.server 8080 --directory docs
```

Abrir http://localhost:8080

## Despliegue

GitHub Pages publica la carpeta `/docs` de `main`. Cloudflare solo maneja el DNS. Hacerlo en este orden, para no dejar el subdominio apuntando a un sitio sin reclamar.

### 1. GitHub Pages

En el plan gratis de GitHub, Pages necesita que el repo sea público.

1. Settings → Pages → Deploy from a branch → `main` y `/docs`.
2. Custom domain: `sorteos.pensolabs.com`.

Con `gh`:

```bash
gh api -X POST repos/crisio/app-sorteos/pages -f build_type=legacy -f "source[branch]=main" -f "source[path]=/docs"
gh api -X PUT repos/crisio/app-sorteos/pages -f cname=sorteos.pensolabs.com
```

### 2. DNS en Cloudflare (zona `pensolabs.com`)

| Tipo | Nombre | Destino | Proxy | TTL |
|---|---|---|---|---|
| CNAME | `sorteos` | `crisio.github.io` | DNS only (nube gris) | Auto |

El destino va sin `https://` y sin el nombre del repo. La nube gris permite que GitHub emita el certificado. Si la zona tiene registros CAA, deben permitir `letsencrypt.org`.

### 3. HTTPS

Cuando GitHub emita el certificado (puede tardar hasta 24 horas):

```bash
gh api -X PUT repos/crisio/app-sorteos/pages -F https_enforced=true
```

### Verificar

```bash
dig +short CNAME sorteos.pensolabs.com   # crisio.github.io.
curl -I https://sorteos.pensolabs.com    # 200
```

## Actualizar

Cada push a `main` que cambie `docs/` se publica solo.

## Participantes

La lista inicial está en `const LIST` dentro de `docs/index.html` y es pública. Los cambios que se hacen en la app se guardan solo en el navegador de ese teléfono (`localStorage`).
