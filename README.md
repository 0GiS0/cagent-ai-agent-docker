# Probando Cagent


Lo primero que hay que hacer es descargase cagent. Forma recomendada (usa jq para parsear JSON de la API de GitHub de forma segura):

```bash
URL_TO_DOWNLOAD=$(curl -fsSL https://api.github.com/repos/docker/cagent/releases/latest \
	| jq -r '.assets[] | select(.name | test("cagent-darwin-amd64")) | .browser_download_url')
echo "Descargando: $URL_TO_DOWNLOAD"
curl -fL "$URL_TO_DOWNLOAD" -o cagent
chmod +x cagent
./cagent --version
```

Si no tienes jq instalado:

```bash
brew install jq
```

Fallback (menos robusto, evita si es posible):

```bash
URL_TO_DOWNLOAD=$(curl -fsSL https://api.github.com/repos/docker/cagent/releases/latest \
	| grep 'browser_download_url.*cagent-darwin-amd64' \
	| cut -d '"' -f 4)
curl -fL "$URL_TO_DOWNLOAD" -o cagent
chmod +x cagent
```

Troubleshooting:

1. Error curl: (3) URL rejected -> Asegúrate de que la variable tiene una URL limpia: `echo "$URL_TO_DOWNLOAD"`.
2. Error curl: (22) The requested URL returned error: 404 -> La release puede haber cambiado el nombre del binario.
3. Error permiso denegado al ejecutar -> `chmod +x cagent`.
4. Verifica que el binario se bajó completo: `ls -lh cagent` (~ decenas de MB).


La forma de llamar a cagent con mi configuración de ejemplo es la siguiente:

```bash
./cagent run github-models-demo.yml --env-from-file .env
```