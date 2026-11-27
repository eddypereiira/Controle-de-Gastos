# Controle de Gastos – versão 5 (gastos, valores recebidos, reservas e empréstimos)

Esta versão **substitui** a v4 no mesmo endereço:
https://eddypereiira.github.io/Controle-de-Gastos/

Seus dados (gastos, histórico, saldo, reservas) ficam no navegador do seu aparelho. Publicar uma nova versão **não mexe neles**.

## Antes de atualizar (2 minutos)
1. Abra o app que você já usa → aba **Backup** → **Baixar backup**. Guarde o arquivo .json.
2. Não limpe os dados do Chrome/navegador durante a atualização.

## Como atualizar no GitHub
1. Extraia o ZIP. Os arquivos devem ficar **soltos na raiz** do repositório (sem pasta):
   `index.html`, `manifest.webmanifest`, `sw.js`, `diagnostico.html`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`, `.nojekyll`
   (Só `index.html` e `sw.js` mudaram em relação à v4; mandar todos não faz mal.)
2. No repositório **Controle-de-Gastos** → **Add file → Upload files** → arraste os arquivos → **Commit changes**.
   Se aparecer arquivo com o mesmo nome, o GitHub substitui. Não crie pasta.
3. Espere 1–2 minutos (aba **Actions** com marca verde).
4. Abra o app. Na primeira abertura ainda aparece a tela antiga e, em alguns segundos, o aviso
   **"Nova versão instalada"** → toque em **Atualizar agora**. (Se o aviso não aparecer, feche e abra o app de novo.)
5. Confira: o saldo, a lista do mês e o histórico devem ser os mesmos de antes. A opção "Adicionar valor" agora se chama **Valor recebido** e há a nova opção **Valor emprestado**.

O app já instalado no celular/computador atualiza sozinho, sem reinstalar.
Se algo parecer estranho, abra `.../Controle-de-Gastos/diagnostico.html`.

## O que há de novo
- **Valor recebido** (verde): novo nome de "Adicionar valor". Funciona igual: aumenta o saldo e conta como entrada.
- **Valor emprestado** (azul): dinheiro que você emprestou e vai receber de volta. Campos: nome da pessoa, descrição ou motivo, valor, data e observações (opcional).
  Ao salvar, o valor sai do saldo disponível e fica como "a receber". **Não conta como gasto.**
- **Área "Empréstimos"** (na tela do mês): para cada empréstimo mostra pessoa, valor emprestado, total devolvido, quanto falta, data e situação (**Pendente**, **Parcialmente pago** ou **Quitado**).
- **Registrar pagamento**: parcial ou total. Cada pagamento volta para o saldo e diminui o que falta.
  Ele **não conta como valor recebido**, porque é só o seu dinheiro voltando.
  O app não deixa pagar mais do que falta.
  Exemplo: empréstimo de R$ 300 → pagamento de R$ 100 (falta R$ 200, Parcialmente pago) → pagamento de R$ 200 (Quitado).
- Pagamentos podem ser editados ou apagados (com "Desfazer"). Apagar um empréstimo apaga também os pagamentos dele registrados no mês.
- **Histórico**: cada mês mostra também Valor emprestado, Valor devolvido e Ainda pendente de recebimento.
- **Ao encerrar o mês**: empréstimos ainda não quitados continuam no mês seguinte, com o que já foi devolvido.
  Eles **não** são descontados de novo do saldo; quando o pagamento chega no mês seguinte, ele entra no saldo desse mês.

## Proteção dos seus dados
- Na primeira abertura da v5, o app guarda uma **cópia exata** dos dados da v4. Aba **Backup → Baixar cópia de antes da versão 5** salva essa cópia em arquivo.
- Nenhum registro antigo é alterado; os empréstimos são um tipo novo, acrescentado ao lado dos outros.
- Backups feitos na v4 (e na v3) continuam podendo ser restaurados na v5.

## Voltar à versão anterior (se precisar)
Basta publicar os arquivos da v4. Atenção: a v4 não conhece empréstimos; ela trataria empréstimos e devoluções como gastos e perderia nome e observações.
Se você já registrou empréstimos, faça um backup antes e prefira ficar na v5.

## Limites do que foi testado
Testado em Chrome automatizado (celular e computador simulados, offline, instalação PWA), simulando o endereço do GitHub Pages.
Não foi possível testar em um aparelho Android real nem no endereço publicado a partir daqui. Depois de publicar, confira no seu aparelho.
