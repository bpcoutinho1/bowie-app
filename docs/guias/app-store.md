# Publicar na App Store

Passo a passo para levar uma versão do Bowie do TestFlight para a App Store. Antes, o build precisa estar no TestFlight ([TestFlight](testflight.md)).

## 0. Antes de começar

- **Conta:** no App Store Connect, não pode haver o aviso amarelo "Atualização das informações de desenvolvedor em andamento". Com ele, o Transporter recusa o envio ("You do not have required contracts", erro 403).
- **Contratos:** em **Negócios**, o **Acordo de apps pagos** precisa estar **Ativo** no nome da Arca Lab, com conta bancária e formulários fiscais completos. Sem ele, a Apple não aprova um app com assinaturas.
- **Número da versão:** o número da versão na loja (ex.: 1.0) tem que ser igual ao `version:` do `pubspec.yaml` (1.0.0). Um build 0.1.0 não aparece para a versão 1.0.

## 1. Gerar e enviar o build

```bash
cd /Users/brunocoutinho/Documents/bowie-app
git checkout main
git pull
./scripts/gerar-ipa.sh
```

No Transporter, arraste o `.ipa` e clique em **Entregar**. Em até 30 minutos, o build aparece em **TestFlight**. Responda a conformidade de exportação (o app não usa criptografia além da padrão) e teste no iPhone.

## 2. Preencher a versão da loja

App Store Connect → **Apps → Bowie** → na coluna da esquerda, **iOS App → 1.0 Preparar para envio**:

1. **Capturas de tela:** iPhone de 6,9" (1320 × 2868, ou 1290 × 2796). São obrigatórias de 1 a 10. Tire no simulador do iPhone 16 Pro Max ou num iPhone grande. Com o app só para iPhone, não precisa de iPad.
2. **Texto promocional** (opcional), **Descrição**, **Palavras-chave** (separadas por vírgula, até 100 caracteres), **URL de suporte** (`https://bowieapp.pet`) e **URL de marketing** (opcional).
3. **Build:** clique em **Adicionar build** e escolha o que você testou.
4. **Informações de revisão do app:**
   - **Login necessário:** marque e informe o email e a senha de uma conta de teste do Bowie com um pet cadastrado.
   - **Notas:** explique que a leitura da carteirinha por IA é do Premium e que a conta de teste pode comprar a assinatura em sandbox.
   - Contato: nome, telefone e email.
5. **Lançamento da versão:** "Lançar manualmente" dá a você a escolha do dia. "Lançar automaticamente" publica assim que for aprovado.

## 3. Assinaturas na primeira versão

Na primeira vez, as assinaturas vão para revisão **junto com a versão**:

1. **Monetização → Assinaturas** → grupo do Bowie: as duas (`bowie.premium.monthly` e `bowie.premium.yearly`) precisam estar com status **Pronta para envio**. Se faltar algo, a página diz o quê (preço, localização em português, captura de tela da tela de compra).
2. Na página da versão, na seção **Compras dentro do app e assinaturas**, clique em **Selecionar** e marque as duas.

## 4. App Privacy e classificação

Se ainda não foram preenchidos, a página **App Privacy** (Privacidade do app) e **Informações do app → Classificação etária** pedem respostas antes do envio. Use os dados de `docs/legal/politica-de-privacidade.md`, os mesmos da Segurança dos dados da Google Play. A URL da política é `https://bowieapp.pet/privacidade/`.

## 5. Enviar para revisão

No topo da página da versão: **Adicionar para revisão** → **Enviar para revisão**. A revisão costuma levar de 1 a 3 dias. O resultado chega por email.

Se a Apple recusar, a mensagem aparece em **Central de resoluções** (Resolution Center). Responda por lá ou corrija e envie um build novo.

## Versões seguintes

1. Mude `version:` no `pubspec.yaml` (ex.: 1.0.1 ou 1.1.0).
2. Gere e envie o build (passo 1).
3. No App Store Connect, clique em **+** ao lado de "iOS App" e crie a versão com o mesmo número.
4. Escolha o build, escreva **O que há de novo** e envie para revisão.
