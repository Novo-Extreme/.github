<!-- Título: tipo(escopo): 🚧 (XTR-1234) descrição curta -->

## Card

XTR-____ — link do card no Notion

## O que muda e por quê

<!-- Em 2 a 4 linhas, para quem revisa. -->

## Destino

- [ ] `develop`
- [ ] `homolog` — só com a evidência de `develop` abaixo
- [ ] `main` (produção) — só depois de validado em `homolog`

## Evidência

<!-- Obrigatória para homolog e main: testes rodados (mvn test / ng test), tela ou API conferida, logs. Print, curl ou link do run. -->

## Conferido

- [ ] A branch saiu da `main` e só foi atualizada com a `main` (nunca com `develop`/`homolog`)
- [ ] Migration nova no padrão `VyyyyMMddHHmmss__...`, conferida contra o banco do ambiente — ou não tem migration
- [ ] DTO Java alterado → interface/type do front no mesmo PR — ou não se aplica
- [ ] Endpoint novo ou alterado: `SecurityFilterChain` do serviço conferido — ou não se aplica
- [ ] Sem senha, token ou dado de cliente no diff
- [ ] Back e front juntos: o backend sobe primeiro
- [ ] O que vale para o time foi para o `rag-xtreme` (`/learn`) — ou não há

## Para o QA (homolog)

<!-- Critérios de aceite e como testar. -->
