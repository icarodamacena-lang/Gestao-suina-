# Gestão Suína — versão inicial 0.1

## O que funciona nesta versão
- Cadastro individual de animais, identificação única, pais e situação.
- Registro de alimentação e custo.
- Registro de coberturas e partos.
- Registro de despesas e vendas.
- Painel com totais básicos.
- Exportação e importação de backup JSON.
- Armazenamento local no navegador e cache PWA para abrir sem internet depois da primeira visita.

## Limitações importantes
- Os dados ficam somente no navegador/aparelho onde foram cadastrados.
- Ainda não há login nem sincronização entre o celular do pai e o seu.
- Para compartilhar com segurança, a próxima etapa será conectar Firebase Authentication e Firestore, com regras de acesso para os dois usuários.
- Não limpe os dados do navegador sem antes exportar um backup.
- Faça testes com dados fictícios antes de usar na criação real.
- A versão atual contabiliza o custo da ração no momento do consumo; não possui estoque de ração.
- O resultado financeiro é uma visão simplificada e não substitui contabilidade completa.

## Como publicar pelo Android
1. Crie uma conta no GitHub pelo navegador.
2. Crie um repositório novo chamado `gestao-suina`.
3. Envie todos os arquivos desta pasta para o repositório (Add file > Upload files).
4. Em Settings > Pages, escolha Deploy from a branch, branch `main`, pasta `/root` e salve.
5. Aguarde a publicação. Abra o endereço gerado no Chrome Android.
6. No Chrome, menu ⋮ > Adicionar à tela inicial / Instalar app.
7. Abra o app uma vez conectado à internet. Depois disso, a interface poderá abrir offline.

Observação: o GitHub Pages hospeda arquivos estáticos; não fornece autenticação nem banco de dados compartilhado.
