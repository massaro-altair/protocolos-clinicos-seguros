# Protocolos Clínicos Seguros - MAPA-AI

Este repositório contém a prova de conceito (PoC) do **Visualizador de Protocolos Clínicos Seguros**, projetado para ser integrado ao ERP de Telemedicina com foco total em **Prevenção de Vazamento de Dados (Data Leakage Prevention - DLP)**.

A aplicação atua como um visualizador "Zero-Trust": os arquivos PDF originais (que devem estar hospedados no Google Drive de forma privada ou outro storage) nunca tocam diretamente o navegador do médico na forma de arquivo. A renderização é puramente visual, desenhada pixel a pixel em memória via Canvas HTML5 usando `pdf.js`.

---

## 👨‍💻 Instruções para a Equipe de TI (Desenvolvimento e Integração)

O módulo foi projetado como uma *Single Page Application* (SPA) extremamente leve em Vanilla JS.

### Arquitetura de Produção Esperada
1. **Frontend (Visualizador)**: O arquivo `index.html` (e suas dependências de CSS/JS inline).
2. **Backend de Proxy (Agente Antigravity)**: É **crucial** que exista um serviço intermediário. O frontend manda um ID interno para o proxy, o proxy baixa o PDF do Google Drive para a RAM do servidor, e envia um stream binário (ArrayBuffer) para o frontend.
   * **REGRA CRÍTICA:** Nunca exponha IDs diretos ou links compartilhados do Google Drive no código fonte ou nas chamadas de rede do frontend.

### Como Integrar (Embed via Iframe)
Para inserir este visualizador dentro da tela do Prontuário do ERP, utilize a tag iframe com as seguintes restrições rigorosas (`sandbox`) para garantir o isolamento:

```html
<iframe 
    src="https://sua-api.hospital.com.br/protocolos?token_sessao=JWT_AQUI" 
    sandbox="allow-scripts allow-same-origin"
    title="Protocolos Clínicos">
</iframe>
```
*Atenção:* Note a ausência das flags `allow-downloads` e `allow-popups`. Isso adiciona uma barreira nativa do navegador contra a extração de arquivos do iframe.

### Políticas CSP (Content Security Policy) Recomendadas
Para garantir que o visualizador não seja incorporado por terceiros e que a URL não seja compartilhada solta, o backend do visualizador deve emitir os seguintes headers HTTP:
* `Content-Security-Policy: frame-ancestors 'self' https://erp.seu-hospital.com.br;`
* `X-Frame-Options: SAMEORIGIN`

---

## 🧪 Instruções para a Equipe de Qualidade (QA e Segurança)

O objetivo desta etapa é validar que o fluxo do médico (buscar e ler rápido) está preservado, enquanto os recursos de cópia/download estão neutralizados.

### Como Iniciar o Teste
1. O repositório conta com um `sample.pdf` (um artigo de exemplo).
2. Para testar o comportamento nativo de integração, abra o arquivo `erp-teste.html` no seu navegador. Este arquivo simula como a aplicação se comporta quando encaixada dentro da interface de um sistema de saúde.

### Roteiro de Testes e Validação (Matriz de Riscos)

| Cenário de Risco / Ação do Usuário | Resultado Esperado e Comportamento do Sistema | Status |
| :--- | :--- | :---: |
| **Leitura Básica** (Médico clica no menu lateral) | O PDF deve ser exibido com total nitidez, ajustando o zoom para melhor legibilidade. | 🟢 |
| **Cópia de Texto** (Tentar selecionar com o mouse) | Bloqueado. Como o texto é uma imagem gerada dinamicamente, o cursor não altera e o texto não pode ser arrastado. | 🟢 |
| **Extração via Menu** (Clique com botão direito do mouse) | Bloqueado. A aplicação possui um interceptador de `contextmenu`. A opção de "Salvar Imagem como" não deve aparecer. | 🟢 |
| **Download por Atalho** (Ctrl+S / Cmd+S) | Bloqueado. O atalho é interceptado e não ativa a janela de "Salvar Arquivo" do Windows/Mac. | 🟢 |
| **Impressão Física ou PDF** (Ctrl+P / Cmd+P) | Bloqueado. A janela de impressão pode não abrir ou o papel deve ser renderizado totalmente **em branco**, devido ao bloqueio CSS `@media print`. | 🟢 |
| **Engenharia Reversa** (Aba Network do F12) | O QA deve inspecionar a rede. Não deve haver nenhum `.pdf` acessível por URL pública ou referência ao Google Drive. Apenas o download do blob interno e das bibliotecas. | 🟢 |

> **Nota para QA:** Esta aplicação não possui controle sobre ferramentas de nível de Sistema Operacional de terceiros (ex: *Snipping Tool*, *Print Screen* manual ou softwares de captura de tela como o *Loom*). Estes devem ser bloqueados através das políticas de software dos computadores gerenciados pelo hospital (MDM). A aplicação protege de forma absoluta contra o roubo do **arquivo vetorial original** e texto pesquisável.
