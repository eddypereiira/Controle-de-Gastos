# Controle de Gastos – versão 4 (gastos, valores adicionados e reservas)

Esta versão **substitui** a anterior no mesmo endereço:
https://eddypereiira.github.io/Controle-de-Gastos/

Seus dados (gastos, histórico, saldo) ficam no navegador do seu aparelho. Publicar uma nova versão **não mexe neles**.

## Antes de atualizar (2 minutos)
1. Abra o app que você já usa → aba **Backup** → **Baixar backup**. Guarde o arquivo .json.
2. Não limpe os dados do Chrome/navegador durante a atualização.

## Como atualizar no GitHub
1. Extraia o ZIP. Os 10 arquivos devem ficar **soltos na raiz** do repositório (sem pasta):
   `index.html`, `manifest.webmanifest`, `sw.js`, `diagnostico.html`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`, `.nojekyll`
2. No repositório **Controle-de-Gastos** → **Add file → Upload files** → arraste os arquivos → **Commit changes**.
   Se aparecer arquivo com o mesmo nome, o GitHub substitui. Não crie pasta `icons/`.
3. Espere 1–2 minutos (aba **Actions** com marca verde).
4. Abra o app **duas vezes**: a primeira abertura baixa a versão nova em segundo plano; a segunda já mostra a tela nova ("Mês atual", três tipos de lançamento). Se aparecer o aviso "Nova versão instalada", toque em **Atualizar**.
5. Confira: o saldo e o histórico devem ser os mesmos de antes.

O app já instalado no celular/computador atualiza sozinho, sem reinstalar.
Se algo parecer estranho, abra `.../Controle-de-Gastos/diagnostico.html`.

## Como funciona agora
- **Novo gasto** (vermelho): reduz o saldo e conta como gasto.
- **Adicionar valor** (verde): aumenta o saldo.
- **Reservar valor** (amarelo): separa uma quantia. Reduz o saldo disponível, mas **não** é gasto.
  Ex.: saldo 1.000 → reservar 200 → saldo 800 e total reservado 200.
- Em uma reserva: **editar**, **cancelar** (o valor volta ao saldo) ou **Usar na compra**.
  Usar na compra registra o gasto e dá baixa na reserva **sem descontar duas vezes**:
  compra igual à reserva → saldo não muda; menor → a sobra volta; maior → a diferença sai do saldo.
  Há "Desfazer uso" e, ao apagar o gasto da compra, a reserva volta a ficar ativa.
- **Mês atual**: lista com filtros Tudo / Gastos / Adicionados / Reservas.
- **Histórico**: cada mês mostra Total de gastos, Total de valores adicionados, Total de valores reservados, Saldo disponível e Total ainda reservado. Reservas nunca são somadas aos gastos.
- Ao **encerrar o mês**, reservas ainda ativas continuam reservadas no mês seguinte (marcadas "do mês anterior").

## Proteção dos seus dados
- Na primeira abertura da v4, o app guarda uma **cópia exata** dos dados antigos. Aba **Backup → Baixar cópia anterior à atualização** salva essa cópia em arquivo.
- Registros antigos viram "gasto" automaticamente; nada é apagado ou alterado.
- Backups feitos na versão anterior continuam podendo ser restaurados.

## Voltar à versão anterior (se precisar)
Basta publicar os arquivos antigos. Atenção: a versão antiga trata "valores adicionados" e "reservas" como gastos. Se você já usou os novos tipos, faça um backup antes e prefira ficar na v4.

## Limites do que foi testado
Testado em Chrome automatizado (celular e desktop simulados, offline, instalação). Não foi possível testar em um aparelho Android real nem no endereço publicado a partir daqui. Depois de publicar, rode `diagnostico.html` e confira a instalação no seu aparelho.
