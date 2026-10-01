# Teste fechado do Diagnóstico — como colocar no ar

A página `diagnostico-beta.html` é o convite que você divulga (no grupo do
Telegram, ou onde quiser). Ela faz três coisas, na ordem:

1. a pessoa **cria a conta HZ** (ou entra na que já tem);
2. a pessoa **confirma o interesse** num formulário curto;
3. a inscrição é gravada no Firestore com o **uid da conta**, que é o que
   você precisa para liberar o acesso.

O resto deste arquivo é a configuração que precisa existir no Firebase para
isso funcionar. São dois passos de dois minutos cada.

---

## Passo 1 · Criar o contador de vagas

É ele que faz a página dizer "3 vagas restantes de 10" e que fecha o teste
sozinho quando a décima pessoa se inscreve.

No painel do Firebase > **Firestore Database** > *Iniciar coleção* (ou
*Adicionar documento*, se a coleção já existir):

| campo | tipo | valor |
|---|---|---|
| ID da coleção | — | `publico` |
| ID do documento | — | `beta_diagnostico` |
| `inscritos` | int64 | `0` |
| `limite` | int64 | `10` |
| `aberto` | boolean | `true` |

A coluna **tipo** é a parte que engana. O painel abre a lista em `string`, e
não existe uma opção chamada "number": o Firestore separa número inteiro
(`int64`) de número com casa decimal (`double`). `inscritos` e `limite` são
contagens, então vão de **`int64`**.

Com o tipo errado as regras recusam a escrita — `"0" + 1` não é `1` para o
Firestore — e a inscrição falha sem dizer por quê. Os nomes dos campos são
minúsculos, sem acento, exatamente como na tabela.

Se escolher `array` por engano, o painel mostra uma linha recuada embaixo do
campo (o primeiro item do array) e um segundo "Adicionar campo" indentado. Ao
trocar para `int64`, essa linha some e sobra um único espaço para o valor.

Depois disso:

- **para fechar o teste antes da hora**, mude `aberto` para `false`;
- **para abrir mais vagas**, aumente o `limite`;
- **para abrir uma segunda rodada do zero**, volte `inscritos` para `0`
  (as inscrições antigas continuam guardadas, só a contagem reinicia).

Se esse documento não existir, a página **continua funcionando**: as
inscrições são gravadas do mesmo jeito, só sem o número da posição e sem o
aviso de "vagas esgotadas".

---

## Passo 2 · Publicar as regras de segurança

Sem este passo **nada funciona**: o Firestore recusa tanto gravar a
inscrição quanto ler o contador, e a pessoa vê uma mensagem de erro.

O arquivo [`firestore.rules`](firestore.rules), na raiz do repositório, é a
cópia oficial das regras do projeto — as suas, as dos cursos e as do teste,
todas juntas. Abra ele, copie o conteúdo inteiro (sem os comentários do topo,
se preferir), e cole em:

Firebase > **Firestore Database** > aba **Regras** > substituir tudo >
**Publicar**.

Como o arquivo já traz as regras que existiam antes, colar tudo é seguro: os
cursos e o controle de compra continuam valendo. Se você mexer nas regras pelo
painel, traga a mudança de volta para o `firestore.rules`, senão as duas
versões se separam e a do repositório vira ficção.

**Para conferir se publicou certo**, o jeito mais direto é abrir
`diagnostico-beta.html` e ver se aparece "10 vagas restantes de 10" embaixo do
título. Esse contador só aparece quando a leitura pública funciona.

Se quiser o diagnóstico exato, abra esta URL no navegador — ela lê o contador
sem login, do mesmo jeito que a página faz (a chave no fim é a pública do
site, a mesma que está no `auth.js`):

```
https://firestore.googleapis.com/v1/projects/hz-invest/databases/(default)/documents/publico/beta_diagnostico?key=AIzaSyDwRn6qhFWCKf2wyMg7zxyfDb3GuaB6xtM
```

- devolveu os campos `inscritos`, `limite` e `aberto` → está tudo certo;
- devolveu `PERMISSION_DENIED` → as regras não foram publicadas;
- devolveu `NOT_FOUND` → as regras estão certas, mas falta o passo 1.

---

## Como ver quem se inscreveu

Firebase > Firestore Database > coleção **`beta_diagnostico`**. Cada
documento é uma pessoa, e o **ID do documento é o uid dela**. Os campos:

| campo | o que é |
|---|---|
| `nome`, `email` | como ela se cadastrou — **o e-mail é o único canal de contato** |
| `momento`, `expectativa` | o que ela respondeu no formulário |
| `situacao` | `vaga` (entrou nas 10), `espera` (lista de espera) ou `registrado` (gravada sem contador) |
| `posicao` | 1 a 10, na ordem de chegada |
| `criadoEm` | data e hora da inscrição |
| `acessoLiberado` | fica `false` até você marcar à mão (veja abaixo) |

Para ordenar pela chegada, use o campo `criadoEm` no painel.

---

## Como liberar o acesso de uma pessoa

É a mesma regra de uma compra — o diagnóstico não sabe distinguir quem
testou de quem pagou, e é isso que a gente quer.

1. copie o **uid** da pessoa (o ID do documento em `beta_diagnostico`);
2. Firestore > coleção **`enrollments`** > documento **`{uid}`** >
   subcoleção **`produtos`** > documento **`diagnostico`**;
3. crie o campo `ativo` (boolean) = **`true`**.

Se o documento `enrollments/{uid}` ainda não existir, o painel deixa criar
na hora, junto com a subcoleção.

Na próxima vez que a pessoa abrir `diagnostico.html` (ou clicar em
"Começar o diagnóstico" na Minha Área), a tela de bloqueio some e ela cai
direto no questionário.

Depois de liberar, vale marcar `acessoLiberado: true` na inscrição dela,
só para você não perder a conta de quem já foi liberado.

**Para tirar o acesso depois do teste**, mude `ativo` para `false` no mesmo
documento.

---

## O que a pessoa vê, passo a passo

1. abre o link → página do teste, com as vagas restantes;
2. cria a conta (e-mail e senha, ou Google);
3. preenche nome, momento financeiro e os dois aceites;
4. recebe a confirmação com a posição dela ("3ª pessoa inscrita"), avisada de
   que você vai escrever de `elisa@hzinvest.com.br`;
5. espera o seu e-mail;
6. você libera o acesso → ela entra na Minha Área e faz o diagnóstico.

---

## Os e-mails que você manda

Toda a comunicação do teste é por e-mail, do seu endereço
`elisa@hzinvest.com.br`. São três mensagens, e o texto abaixo é um ponto de
partida — a coluna `nome` da inscrição tem o primeiro nome de cada pessoa, e
a `expectativa` tem a pergunta que ela quer ver respondida (vale citar).

**1. Acesso liberado** — logo depois de marcar `ativo: true`:

> **Assunto:** Seu acesso ao Diagnóstico Financeiro está liberado
>
> Oi, {nome}! Obrigada por topar testar o diagnóstico antes de todo mundo.
>
> Seu acesso já está liberado. É só entrar em hzinvest.com.br/minha-area.html
> com a conta que você criou e clicar em "Começar o diagnóstico". São cerca de
> 15 minutos, dá para salvar e continuar depois, e o relatório é gerado na hora.
>
> Se der qualquer erro, ou se a tela pedir uma compra, me responda este e-mail
> que eu resolvo.
>
> Elisa · HZ Invest

**2. Lembrete** — para quem não respondeu em cinco ou seis dias (dá para ver
quem já fez: a inscrição existe, mas não apareceu diagnóstico no Supabase com
o e-mail dela):

> **Assunto:** Conseguiu fazer o diagnóstico?
>
> Oi, {nome}! Passando para saber se você conseguiu fazer o diagnóstico. Se
> travou em alguma parte, me conta qual — é exatamente esse tipo de coisa que
> eu preciso descobrir antes de abrir as vendas.

**3. Pedido de feedback** — depois que ela fez:

> **Assunto:** O que você achou do diagnóstico?
>
> Oi, {nome}! Vi que você fez o diagnóstico. Me conta, sem filtro:
>
> 1. Teve alguma pergunta confusa ou difícil de responder?
> 2. O relatório respondeu a sua dúvida ("{expectativa}")?
> 3. Teve algum número que não bateu com a sua realidade?
> 4. O que faltou?
>
> Pode responder em tópicos, do jeito que for mais rápido.

**Quem ficou na lista de espera** merece uma resposta também, nem que seja
uma linha: as pessoas com `situacao: espera` no Firestore.

Vale mandar um a um, ou em cópia oculta (Cco) se for o mesmo texto — nunca em
cópia aberta, para não expor o e-mail de uma pessoa para as outras.

---

## Quando o produto entrar à venda

Três mudanças, todas em `diagnostico-lp.html`:

1. `HZ_EM_BREVE = false` — tira o aviso de "em breve" e os botões voltam a
   apontar para o checkout;
2. `HZ_CHECKOUT_URL` — cole o link de pagamento do provedor que você usar;
3. opcional: apague o link para o teste fechado no `index.html`
   (`diagnostico-beta.html`), se não quiser mais receber inscrições — ou
   deixe `aberto: false` no contador, que a página passa a receber só lista
   de espera.

A página do teste pode continuar no ar: ela não é indexada pelo Google
(`noindex`), então só chega nela quem tem o link.
