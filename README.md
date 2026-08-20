# Landing Page Oficial da Canali Company

Página de captação da Canali Company. Um arquivo HTML, sem build e sem
dependência de framework: abre com dois cliques e sobe em qualquer
hospedagem estática.

```
index.html      a página inteira (marcação, estilos e scripts)
favicon.svg     ícone da aba
assets/         foto, prints de depoimento e imagem de compartilhamento
```

## Rodar localmente

Abra o `index.html` no navegador. Só isso.

Se preferir servir por HTTP (necessário para testar a prévia de
compartilhamento):

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Publicar

Qualquer hospedagem de site estático serve, sem configuração:

| Serviço | Como |
| --- | --- |
| Vercel | Importe o repositório. Não escolha framework — é site estático. |
| Netlify | Importe o repositório. Deixe o comando de build vazio e a pasta de publicação como `.` |
| GitHub Pages | Settings → Pages → Deploy from a branch → raiz da branch principal |
| Cloudflare Pages | Importe o repositório. Sem comando de build. |

### Antes de apontar o domínio

No `<head>` do `index.html`, troque `SEU-DOMINIO.com.br` pelo domínio real
nas duas linhas marcadas: `canonical` e `og:image`. Sem URL absoluta, o
WhatsApp e o Instagram não mostram a imagem na prévia do link.

## Manutenção

- **Textos, depoimentos e links**: estão direto no `index.html`, cada
  dobra com um comentário indicando onde começa.
- **Imagens**: veja `assets/README.md` para nomes, formatos e o cuidado com
  dados pessoais nos prints de depoimento.
- **Contato**: o número do WhatsApp aparece em três lugares — no botão
  flutuante, no rodapé e na constante `WHATSAPP_NUMBER` do script. Se ele
  mudar, troque nos três.
- **Estilos**: o Tailwind vem por CDN e é configurado no bloco
  `tailwind.config` do `<head>`. Para tirar o custo de compilar no browser,
  gere um CSS com `npx tailwindcss` e troque o script pelo arquivo pronto.

## Formulário

O formulário não envia nada para servidor nenhum: valida os campos no
navegador e abre o WhatsApp com a mensagem e os dados do lead já
preenchidos. Não há backend para manter, e nenhum dado fica armazenado
aqui.
