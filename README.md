#!/usr/bin/env bash
# -----------------------------------------------------------------
# create-github-repo.sh
#   - Crea un repositorio en tu cuenta de GitHub.
#   - Descarga la plantilla ZIP de POS‑Lite.
#   - Inicializa Git, hace commit y lo push al repo recién creado.
#
# Requisitos:
#   * git, curl, unzip, bash
#   * GitHub Personal Access Token con scope "repo"
# -----------------------------------------------------------------

set -euo pipefail

# ----------  CONFIGURABLE VARIABLES ----------
# URL del ZIP que contiene la plantilla completa del proyecto.
# 👉  ACTUALMENTE ES UN PLACEHOLDER.  Sustitúyelo por la URL real
#     del ZIP que descargaste en la respuesta anterior (opción 1).
#     Por ejemplo: https://github.com/tu-usuario/pos-lite/archive/refs/heads/main.zip
ZIP_URL="https://raw.githubusercontent.com/placeholder/pos-lite/main/template.zip"

# Nombre del repositorio que se creará en GitHub.
REPO_NAME="${1:-pos-lite}"                         # puedes pasar otro nombre como primer argumento

# Tu nombre de usuario de GitHub.
GITHUB_USER="${2:-$(git config user.name)}"        # si no lo pasas, intenta leerlo de tu config local

# Tu Personal Access Token (PAT).  Puedes:
#   - Pasarlo como tercer argumento,
#   - Exportarlo como variable de entorno GITHUB_TOKEN,
#   - O escribirlo directamente en la variable TOKEN (menos seguro).
TOKEN="${3:-${GITHUB_TOKEN:-}}"

# ----------  VALIDATIONS ----------
if [[ -z "$TOKEN" ]]; then
  echo "❌  ERROR: No se encontró un token de acceso."
  echo "    - Puedes pasarlo como tercer argumento: ./create-github-repo.sh <repo> <user> <token>"
  echo "    - O exportarlo antes: export GITHUB_TOKEN=xxxxxxxx"
  exit 1
fi

if [[ "$ZIP_URL" == *placeholder* ]]; then
  echo "❌  ERROR: Aún no reemplazaste la variable ZIP_URL con la URL real del archivo ZIP."
  echo "    - Descarga el ZIP desde la respuesta anterior (opción 1) y súbelo a un sitio accesible"
  echo "      (GitHub Releases, un Gist, tu propio storage, etc.)."
  exit 1
fi

# ----------  1️⃣ CREAR REPOSITORIO EN GITHUB ----------
echo "🚀  Creando repositorio \"$REPO_NAME\" en la cuenta \"$GITHUB_USER\" ..."
CREATE_RESPONSE=$(curl -s -o /dev/null -w "%{http_code}" -X POST \
  -H "Authorization: token $TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/user/repos \
  -d "{\"name\":\"$REPO_NAME\",\"private\":false}")

if [[ "$CREATE_RESPONSE" -ge 200 && "$CREATE_RESPONSE" -lt 300 ]]; then
  echo "✅  Repositorio creado."
else
  echo "❌  No se pudo crear el repositorio (código HTTP $CREATE_RESPONSE)."
  echo "    Revisa que el nombre no exista y que el token tenga permisos."
  exit 1
fi

# ----------  2️⃣ DESCARGAR Y DESCOMPRIMIR PLANTILLA ----------
TMP_DIR=$(mktemp -d)
echo "📦  Descargando plantilla desde $ZIP_URL ..."
curl -L -s -o "$TMP_DIR/template.zip" "$ZIP_URL"

echo "🗂️  Descomprimiendo..."
unzip -q "$TMP_DIR/template.zip" -d "$TMP_DIR"

# El ZIP normalmente descomprime a una carpeta con nombre `<repo>-main` o similar.
# Buscamos la primera carpeta dentro de TMP_DIR.
TEMPLATE_DIR=$(find "$TMP_DIR" -mindepth 1 -maxdepth 1 -type d | head -n 1)

if [[ -z "$TEMPLATE_DIR" ]]; then
  echo "❌  No se encontró la carpeta descomprimida."
  exit 1
fi

# Renombramos la carpeta al nombre definitivo del repo
mv "$TEMPLATE_DIR" "$REPO_NAME"

# ----------  3️⃣ INICIALIZAR GIT Y PUSH ----------
cd "$REPO_NAME"

echo "🔧  Inicializando Git..."
git init
git add .
git commit -m "Initial commit – POS‑Lite"
git branch -M main

REMOTE_URL="https://github.com/${GITHUB_USER}/${REPO_NAME}.git"
git remote add origin "$REMOTE_URL"

echo "📤  Haciendo push al repositorio remoto..."
git push -u origin main

echo "🎉  ¡Todo listo!"
echo "    • Repositorio: https://github.com/${GITHUB_USER}/${REPO_NAME}"
echo "    • Puedes clonar con: git clone $REMOTE_URL"
