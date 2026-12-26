# MotoGestor 0.3

Versão inicial conectada ao Supabase.

## Publicação
Substitua no repositório GitHub os arquivos `index.html`, `manifest.json` e `sw.js` pelos desta pasta. Aguarde a publicação do GitHub Pages e atualize o site.

## Banco
Esta versão usa as tabelas `entries`, `shifts`, `vehicle_records` e `user_settings` e as políticas RLS criadas no projeto Supabase.

## Segurança
A chave `sb_publishable_` é uma chave pública de cliente. Nunca coloque `service_role`, chave `secret` ou senha do banco no navegador ou no GitHub. A proteção dos dados depende das políticas RLS; teste com duas contas diferentes antes de convidar usuários reais.

## Observações
- A confirmação de e-mail pode estar ativa no Supabase. Nesse caso, confirme o e-mail antes do primeiro login.
- O aplicativo ainda não possui integração automática com Uber ou 99.
- Esta é uma versão inicial para testes, não uma versão pronta para lançamento comercial.
