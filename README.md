# Sala Secreta — PC-AM

Funil de captação para a live **SALA SECRETA · Polícia Civil do Amazonas**.

## Páginas
- **`index.html`** — Página de captação (Nome, E-mail, WhatsApp + qualificadora *Escolaridade*).
  - Qualificados (**Cursando Ensino Superior** / **Ensino Superior Completo**) → disparam evento `Lead` no Meta Pixel e seguem para `obrigado.html`.
  - Desqualificados (**Fundamental** / **Médio**) → recebem mensagem educada (evento `LeadDesqualificado`), sem redirecionamento.
- **`obrigado.html`** — Página de obrigado dos qualificados. Botão para o grupo do WhatsApp + redirecionamento automático em **5 segundos**.

## Configuração
- **Meta Pixel:** `1209218556115745` (em ambas as páginas).
- **Grupo WhatsApp:** `https://sndflw.com/i/wnIQeqY7uxS6GRcgPj2p`

Sem backend: a qualificação é client-side e a captura da lista acontece no grupo do WhatsApp + eventos do Pixel.
