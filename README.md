# Contas

Controle financeiro simples, por mês: despesas **A PAGAR** (vermelho) e **PAGO** (verde), total a pagar sempre visível,
parcelas automáticas, tema escuro, cores personalizáveis e relatório do mês em PDF.
Funciona offline e guarda os dados **somente no aparelho**.

## Instalar no iPhone
1. Abra o endereço do app no **Safari**.
2. Toque em **Compartilhar** → **Adicionar à Tela de Início**.

## Como usar
- **+ Despesa**: nome, valor em reais e, se quiser, parcelas (as próximas parcelas já aparecem nos meses seguintes).
- **Segurar** uma despesa: editar. **Arrastar** a lista para os lados: trocar de mês.
- **⋮ → Configurações**: tema escuro, cores, relatório do mês (PDF) e backup.

## Gastos do Dia a Dia (Apple Pay)
No topo do app, toque em **Dia a Dia** para ver os gastos do mês por categoria e por compra.

As compras do Apple Pay chegam por uma automação do app **Atalhos**, que grava cada compra no arquivo `gastos.csv`:
1. Atalhos → **Automação** → **+** → **Carteira** (ou **Transação**). Escolha o cartão, marque **Executar Imediatamente** e crie uma automação em branco.
2. Ação **Texto**, com os campos separados por `;`: **Data Atual** (formato personalizado `yyyy-MM-dd HH:mm`); **Entrada do Atalho → Valor**; **Entrada do Atalho → Comerciante**; **Entrada do Atalho → Cartão ou Passe**.
3. Ação **Anexar ao Arquivo de Texto**: arquivo `gastos.csv` na pasta Atalhos do iCloud Drive, com nova linha.

No app, toque em **⟳ Atualizar Gastos** e escolha o `gastos.csv`. Compras repetidas não entram duas vezes.
- Toque numa compra para mudar o nome do lugar e a categoria (valem para todas as compras naquele lugar, inclusive as próximas) ou apagá-la.
- **+ Gasto**: lança à mão o que não passa pelo Apple Pay, como Pix e dinheiro.
- O backup (Exportar Dados) também leva os gastos do dia a dia.

## Levar os dados do app Android
No Android: **⋮ → Configurações → Exportar Dados** (gera `contas-backup-AAAA-MM-DD.json`).
No iPhone: **⋮ → Configurações → Importar Dados** e escolha o arquivo.
