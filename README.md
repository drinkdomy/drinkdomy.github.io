# Funil Domy: app Domy+, order bump, upsell, downsell e cross-sell

Arquivos prontos para o funil da **Domy** (checkout B4you): o app **Domy+** vendido como order bump e as páginas pós-compra.

```
domy-funil/
├── app/            → App Domy+ (PWA): rotina, receitas, evolução e Protocolo 21 Dias
├── upsell/         → Oferta 1: 2 potes por R$ 247
├── downsell/       → Se recusar o upsell: 1 pote por R$ 127
├── cross-sell/     → Protocolo Barriga Desinchada 21 Dias por R$ 47
├── obrigado/       → Página final (obrigado e próximos passos)
├── assets/         → Imagens do order bump e mockups do app
└── index.html      → Redireciona para o site da Domy
```

---

## 1. Como o funil funciona

```
Checkout B4you (kit de potes)
  └─ Order bump: App Domy+ ........................ R$ 27,90
        ↓ pagamento aprovado
UPSELL  2 potes   ..................................... R$ 247,00
  ├─ SIM → CROSS-SELL
  └─ NÃO → DOWNSELL  1 pote  ......................... R$ 127,00
              ├─ SIM → CROSS-SELL
              └─ NÃO → CROSS-SELL
CROSS-SELL  Protocolo 21 Dias ........................ R$ 47,00
  ├─ SIM → OBRIGADO
  └─ NÃO → OBRIGADO
```

| Oferta | Preço | De | Desconto | Tipo |
|---|---|---|---|---|
| App Domy+ (order bump) | R$ 27,90 | — | — | Digital |
| Upsell 2 potes | R$ 247,00 | R$ 394,00 | 37% (R$ 123,50 o pote) | Físico |
| Downsell 1 pote | R$ 127,00 | R$ 197,00 | 35% | Físico |
| Protocolo 21 Dias (cross-sell) | R$ 47,00 | R$ 97,00 | 51% | Digital (dentro do app) |

Todos os preços aparecem no texto das páginas. Se mudar algum valor, troque também na página correspondente (procure por `247`, `127` ou `47`).

---

## 2. Publicar as páginas

### Publicado no GitHub Pages
Repositório: `https://github.com/drinkdomy/drinkdomy.github.io` (organização **drinkdomy**). Tudo o que for enviado para a branch `main` vai para o ar em 1 ou 2 minutos:
   - App: `https://drinkdomy.github.io/app/`
   - Upsell: `https://drinkdomy.github.io/upsell/`
   - Downsell: `https://drinkdomy.github.io/downsell/`
   - Cross-sell: `https://drinkdomy.github.io/cross-sell/`
   - Obrigado: `https://drinkdomy.github.io/obrigado/`

> Para usar o domínio da marca (ex.: `app.drinkdomy.com.br`), crie um registro **CNAME** no DNS apontando para `drinkdomy.github.io` e coloque o domínio em *Settings → Pages → Custom domain*.

### Alternativa: no próprio site (drinkdomy.com.br)
Suba as pastas por FTP / gerenciador de arquivos na raiz do WordPress, por exemplo: `drinkdomy.com.br/app/`, `drinkdomy.com.br/upsell/` etc. Mantenha a pasta `assets/` junto, porque o cross-sell usa `../assets/mockup-protocolo.png`.

---

## 3. Configurar na B4you

### 3.1 Criar os produtos
| Produto na B4you | Preço | Entrega |
|---|---|---|
| App Domy+ | R$ 27,90 | Digital: e-mail com link e código (ver 3.5) |
| Domy 2 potes (oferta pós-compra) | R$ 247,00 | Físico, frete grátis |
| Domy 1 pote (oferta pós-compra) | R$ 127,00 | Físico, frete grátis |
| Protocolo Barriga Desinchada 21 Dias | R$ 47,00 | Digital: e-mail com link e código (ver 3.5) |

### 3.2 Order bump (no checkout dos kits Domy)
Adicione o produto **App Domy+** como order bump em todas as ofertas de potes (1, 2 e 3 potes).

- **Imagem:** `assets/orderbump-app-domy-400.png` (ou a versão `-1080.png`, se o campo aceitar imagem grande)
- **Título (chamada):**
  `SIM! Quero o App Domy+ por apenas R$ 27,90`
- **Descrição:**
  `Sua rotina Domy no celular: lembrete da dose, controle de água, 26 receitas com Domy (drinks, smoothies e doces leves) e acompanhamento de peso e cintura. Acesso imediato por e-mail. Pagamento único, sem mensalidade.`
- **Descrição curta (se o campo for pequeno):**
  `App com lembrete da dose, 26 receitas e sua evolução. Acesso imediato.`

### 3.3 Upsell, downsell e cross-sell
No funil / pós-venda do produto principal:

1. **Página de upsell:** URL da pasta `upsell/`, ofertando o produto *Domy 2 potes*.
2. **Se recusar o upsell:** URL da pasta `downsell/`, ofertando *Domy 1 pote*.
3. **Depois do upsell ou do downsell (aceitando ou recusando):** URL da pasta `cross-sell/`, ofertando o *Protocolo 21 Dias*.
4. **Página final (obrigado):** URL da pasta `obrigado/`.

### 3.4 Colar os links de aceite nas páginas
Cada página tem um bloco **CONFIGURAÇÃO** no início do arquivo `index.html`:

```js
var CONFIG = {
  LINK_SIM: "https://checkout.b4you.com.br/COLE-AQUI-LINK-ACEITAR-UPSELL",  // link do botão SIM
  LINK_NAO: "../downsell/",   // para onde vai quem recusa
  GARANTIA_DIAS: 0,           // 30 mostra o selo de garantia; 0 esconde
  META_PIXEL_ID: "",          // opcional
};
```

- **LINK_SIM:** o link de aceite / compra 1 clique que a B4you gera para aquela oferta.
- **Botão pronto da B4you:** se a B4you te der um código de botão (script/HTML), cole dentro de `<div id="b4you-embed"></div>`, que já está na página. O botão verde da página some sozinho.
- **Parâmetros da URL:** tudo o que a B4you mandar na URL (id da venda etc.) é repassado automaticamente para os links de SIM e NÃO.

### 3.5 E-mails de entrega (produtos digitais)
Os links abaixo já usam o endereço publicado.

**App Domy+ (order bump, e também para quem comprar o upsell ou o downsell, que incluem o app):**
```
Seu App Domy+ está liberado! 💗
Toque no link para abrir: https://drinkdomy.github.io/app/?acesso=DOMY2026
Ou abra https://drinkdomy.github.io/app/ e digite o código: DOMY2026
Dica: adicione o app à tela inicial do celular para abrir com um toque.
```

**Protocolo 21 Dias:**
```
Seu Protocolo Barriga Desinchada 21 Dias está liberado! 🎉
Toque no link: https://drinkdomy.github.io/app/?acesso=DOMY2026&protocolo=DESINCHA21
O link já libera o app Domy+ e o Protocolo. Se pedir código, use: DESINCHA21
```

---

## 4. O que editar no app (`app/index.html`)
Bloco `CONFIG` no início do `<script>`:

| Campo | O que é |
|---|---|
| `CODIGOS_APP` | Códigos que liberam o app (padrão `DOMY2026`) |
| `CODIGOS_PROTOCOLO` | Códigos que liberam o Protocolo (padrão `DESINCHA21`) |
| `CHECKOUT_PROTOCOLO` | Link de checkout do Protocolo (vendido dentro do app para quem ainda não tem) |
| `KITS` | Preços e links de checkout de 1, 2 e 3 potes (botão **Recomprar**) |
| `CUPOM_RECOMPRA` | Cupom exibido no aviso de recompra (opcional) |
| `WHATSAPP` / `INSTAGRAM` | Suporte e rede social |
| `AVISO_RECOMPRA_DIAS` | Quantos dias antes de acabar o Domy o app mostra o aviso de recompra (padrão 7) |

**O que o app faz:** código de acesso → cadastro em 4 passos (nome, foco, nº de potes e data de início, horário) → aba **Hoje** (dose, água, hábitos, inchaço e fome, dica e receita do dia, aviso de recompra) → **Receitas** (26) → **21 Dias** (bloqueado até comprar) → **Evolução** (peso, cintura, últimos 7 dias) → **Mais** (lembrete no calendário, instalar na tela inicial, suporte, recompra).

Os dados da cliente ficam salvos só no celular dela (nada vai para servidor).

---

## 5. Pendências antes de ligar
- [ ] Criar os 4 produtos na B4you (seção 3.1)
- [ ] Colar o `LINK_SIM` de cada página (upsell, downsell, cross-sell)
- [ ] Ajustar `LINK_NAO` se as páginas não ficarem em pastas vizinhas
- [ ] Preencher `KITS`, `CHECKOUT_PROTOCOLO`, `WHATSAPP` e `INSTAGRAM` no app
- [ ] Trocar os códigos `DOMY2026` / `DESINCHA21` se quiser códigos próprios
- [ ] Colocar o `WHATSAPP` real na página `obrigado/`
- [ ] Definir se haverá garantia nos potes (`GARANTIA_DIAS`). Hoje a página de vendas não informa garantia, por isso vem desligado. No Protocolo vem ligado com 7 dias (prazo de arrependimento de produto digital).
- [ ] (Opcional) `META_PIXEL_ID` nas páginas
- [ ] Testar uma compra completa no celular

## 6. Cuidados
- **Códigos de acesso:** a liberação é simples, feita no próprio app. Serve para infoproduto de ticket baixo, mas quem tiver o código consegue abrir. Se vazar, troque o código e reenvie para as compradoras.
- **Promessas:** as páginas falam de rotina, saciedade, inchaço e leveza, sem prometer emagrecimento garantido. Mantenha essa linha também nos anúncios, para evitar reprovação no Meta e problemas com a Anvisa.
- **Fotos do produto:** as páginas usam as fotos reais hospedadas em `drinkdomy.com.br/wp-content/uploads/2026/04/`. Se alguma foto for trocada ou apagada no site, ela some da página (o upsell e o downsell mostram um pote desenhado no lugar).
