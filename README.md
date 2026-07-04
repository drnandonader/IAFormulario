# Formulário — Diagnóstico de Ideia (MECSMA)

Formulário estático (HTML puro, sem backend). Quem preencher clica em **"Salvar minhas respostas"**, o navegador baixa um arquivo `.txt` com tudo o que foi respondido, e a pessoa te envia esse arquivo por e-mail ou WhatsApp.

## Antes de publicar — edite 2 linhas

Abra `index.html`, procure por `CONFIGURAÇÃO` perto do final do arquivo e troque:

```js
const CONTACT_EMAIL = "seu-email@exemplo.com";   // seu e-mail real
const CONTACT_WHATSAPP = "5524999999999";        // seu número: DDI+DDD+número, só dígitos
```

Isso faz os botões "Enviar aviso por WhatsApp/e-mail" (que aparecem depois de salvar) apontarem para você. O arquivo em si é sempre baixado no computador da pessoa — esses botões só avisam que ela vai te mandar.

## Deploy no Vercel — 3 formas

**Opção 1 — Dashboard (mais simples, sem instalar nada)**
1. Acesse [vercel.com](https://vercel.com) e crie uma conta (pode usar GitHub/Google).
2. Clique em "Add New" → "Project".
3. Escolha "Deploy" sem repositório / arraste a pasta `mecsma-form` (ou o arquivo `index.html`) na área de upload.
4. Pronto — o Vercel gera um link tipo `mecsma-form.vercel.app`.

**Opção 2 — Vercel CLI**
```bash
npm install -g vercel
cd mecsma-form
vercel --prod
```
Siga as perguntas (login, nome do projeto) e o link de produção aparece no terminal.

**Opção 3 — GitHub + import automático**
1. Suba a pasta para um repositório novo no GitHub.
2. No Vercel, "Add New" → "Project" → "Import Git Repository" → selecione o repositório.
3. Deixe tudo padrão (é HTML estático, não precisa de build command) → "Deploy".
4. Qualquer novo push no repositório atualiza o site automaticamente.

## Testar localmente antes de publicar

Só abrir o `index.html` direto no navegador já funciona (é só HTML/CSS/JS, sem dependências externas de servidor).
# IAFormulario
