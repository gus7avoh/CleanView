# CleanView

Projeto para reunir as informações do portal do aluno da Anhanguera em uma interface mais simples e limpa.

> **Status: em desenvolvimento.** O back-end tem um primeiro crawler, que faz login no portal e consulta o quadro de horários. O front-end ainda está com a estrutura inicial do Vite e não se comunica com o back-end.

## Como funciona

1. O Playwright abre o navegador e faz login no portal com as suas credenciais.
2. O crawler requisita a página do quadro de horários.
3. O conteúdo recebido é exibido no terminal.

## Tecnologias

- **Back-end:** TypeScript, Playwright, tsx e dotenv
- **Front-end:** Vue 3, TypeScript e Vite

## Como executar

Pré-requisito: Node.js 22 ou superior.

```bash
git clone https://github.com/gus7avoh/CleanView.git
cd CleanView
```

### Crawler

```bash
npm install
npx playwright install chromium
```

Crie um arquivo `.env` na raiz com as suas próprias credenciais do portal:

```dotenv
USER=seu-cpf
PASSWORD=sua-senha
```

O `.env` está no `.gitignore` e nunca deve ser commitado. No Linux e no macOS, `USER` já existe no sistema e tem prioridade sobre o `.env`, então informe o valor ao executar: `USER=seu-cpf npx tsx ...`.

Execute a partir da raiz:

```bash
npx tsx back-end/src/infra/crawlers/login.ts
```

### Front-end

```bash
cd front-end/cleanView
npm install
npm run dev
```

## Estrutura

```text
CleanView/
├── back-end/src/infra/
│   ├── clients/
│   │   ├── PlaywrightClient.ts   # controle do navegador
│   │   └── TsClient.ts           # requisições HTTP tipadas
│   └── crawlers/login.ts         # login e quadro de horários
└── front-end/cleanView/          # aplicação Vue
```

## Próximos passos

- [ ] Extrair os dados do HTML do quadro de horários
- [ ] Expor os dados em uma API
- [ ] Criar a interface em Vue

## Aviso

Projeto pessoal de estudo, sem vínculo com a Anhanguera ou a Kroton. Use somente com a sua própria conta.

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
