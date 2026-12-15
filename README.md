# OMNI SMP

Site oficial do OMNI SMP.

## Painel administrativo

Acesse `/admin.html` depois de configurar o backend. O painel reúne:
- inscrições enviadas pelo formulário do site;
- consulta das respostas, status e impressão da ficha em PDF;
- editor visual por página para textos, fontes, cores, fundo e imagens;
- publicação e edição de notícias.

## Backend Cloudflare

O projeto usa Cloudflare Workers, D1 e, opcionalmente, R2 para imagens.

1. Instale o Wrangler: `npm install -g wrangler`.
2. Entre na sua conta: `wrangler login`.
3. Crie o banco: `wrangler d1 create omni-smp`.
4. Copie o ID retornado e configure o binding `DB` no arquivo `wrangler.toml`, usando `wrangler.toml.example` como modelo.
5. Aplique a estrutura inicial: `wrangler d1 execute omni-smp --remote --file=migrations/0001_initial.sql`.
6. Configure a senha e a chave de sessão: `wrangler secret put ADMIN_PASSWORD` e `wrangler secret put SESSION_SECRET`. Use uma chave aleatória longa para SESSION_SECRET.
7. Para upload de imagens, crie um bucket R2 chamado `omni-smp-media` e habilite o binding `MEDIA` conforme o exemplo.
8. Publique com `wrangler deploy`.

O arquivo `wrangler.toml.example` é um modelo. Ele ainda precisa ser copiado para `wrangler.toml` e receber o ID real do banco D1 antes do deploy. Não coloque senhas ou tokens no GitHub.

## Observações

- As inscrições são enviadas pelo próprio site e armazenadas no D1.
- A ficha em PDF pode ser impressa/salva pelo jogador ou pela equipe a partir da inscrição.
- O editor visual salva as personalizações por página no D1.
- O upload de imagens depende do bucket R2; até lá, o editor aceita URLs de imagem.
- O código no GitHub não significa que a versão já esteja publicada no Cloudflare.
