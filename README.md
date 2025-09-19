
# 🤖`cagent`🤖 with GitHub Models 

Hola developer 👋🏻! This repository shows a minimal example of downloading and running the `cagent` AI agent runtime with GitHub Models as a LLM provider.

## 1. Download the latest `cagent` binary 💾

Recommended (uses `jq` to safely parse GitHub's JSON API):

```bash
URL_TO_DOWNLOAD=$(curl -fsSL https://api.github.com/repos/docker/cagent/releases/latest \
  | jq -r '.assets[] | select(.name | test("cagent-darwin-amd64")) | .browser_download_url')
echo "Downloading: $URL_TO_DOWNLOAD"  # Just for visibility
curl -fL "$URL_TO_DOWNLOAD" -o cagent
chmod +x cagent
./cagent version
```

If you don't have jq:

```bash
brew install jq
```

## 2. Environment variables (.env) ⚙️

Copy the sample file and edit it:

```bash
cp .env-sample .env
```

The name of the variable MUST be exactly as shown below.

```dotenv
OPENAI_API_KEY=sk-...
```

### GitHub Personal Access Token (PAT) 🔐

Create a PAT here: https://github.com/settings/tokens

Required scopes (minimum):
- `models:read` (sometimes surfaced under "Models" depending on UI version)

Then in your `.env` add:

```dotenv
GITHUB_TOKEN=ghp_your_pat_here
```

## 3. Run the sample agent 🧪

Assuming you have a config file like `github-models-demo.yml` (adjust the name if different):

```bash
./cagent run github-models-demo.yml --env-from-file .env
```

¡Nos vemos 👋🏻!