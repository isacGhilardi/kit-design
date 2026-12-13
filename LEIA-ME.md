# Kit de design

O visual do painel do ProcessoFácil, separado do projeto para usar em outros sistemas.
Abra o `exemplo.html` no navegador para ver tudo funcionando (tem botão de claro/escuro).

## O que tem aqui

| Pasta / arquivo | Para que serve |
|---|---|
| `css/tokens.css` | Cores, fontes e fundo, no claro e no escuro. **Mudar a identidade = mudar só este arquivo.** |
| `css/componentes.css` | Grupos, cards, KPIs, tabela, paginação, busca, chips, abas, pílulas, formulário, modal, gráfico, menu lateral |
| `react/kit.tsx` | Os mesmos componentes em React (`Pagina`, `Topo`, `Grupo`, `Kpi`, `Tabela`, `Modal`, `Campo`, `Botao`...) |
| `fontes/` | Inter Tight (texto) e Bricolage Grotesque (marca), licença OFL |
| `exemplo.html` | Página de demonstração só com HTML e CSS |

## Regras do visual

- Fundo cinza claro; **grupos** cinza (`k-grupo`) com **cards brancos** dentro (`k-kpi`, `k-tabela-caixa`).
- Número grande e leve nos indicadores; no máximo **um card escuro** por tela (`k-kpi-escuro`).
- Cor só com sentido: **granada** (`--sl-acento`) só para urgente, **verde** (`--sl-ok`) só para "ok". O resto é grafite.
- Cantos bem arredondados (grupo 26px, card 22px, botão e chip em pílula).
- Escuro: coloque `class="tema-escuro"` na tag `<html>`.

## Usar num projeto qualquer (HTML, PHP, Django, Laravel...)

1. Copie a pasta `kit-design` para a pasta pública do projeto.
2. No `<head>`:
   ```html
   <link rel="stylesheet" href="/kit-design/css/tokens.css">
   <link rel="stylesheet" href="/kit-design/css/componentes.css">
   ```
3. Envolva a tela em `<div class="sl-palco k-pagina">` e copie os blocos do `exemplo.html`.

## Usar num projeto React (Vite)

1. `npm i lucide-react` (ícones).
2. Copie a pasta `kit-design` para `src/kit-design`.
3. No `main.tsx`:
   ```ts
   import './kit-design/css/tokens.css';
   import './kit-design/css/componentes.css';
   ```
4. Nas telas:
   ```tsx
   import { Pagina, Topo, Grupo, Kpi, Botao } from './kit-design/react/kit';

   <Pagina>
     <Topo titulo="Clientes" acoes={<Botao escuro>Novo cliente</Botao>} />
     <Grupo titulo="Resumo">
       <div className="k-grade k-g3">
         <Kpi rotulo="Ativos" valor={42} />
         <Kpi rotulo="Urgentes" valor={3} tom="urgente" nota="vencem esta semana" />
         <Kpi rotulo="Em foco" valor={9} escuro />
       </div>
     </Grupo>
   </Pagina>
   ```
   Funciona com ou sem Tailwind. O `Migalha` sem `onClick` dispara o evento `kit:ir` com o destino; escute com
   `window.addEventListener('kit:ir', (e) => navegar(e.detail))`.

## Trocar a identidade num projeto novo

Edite só `css/tokens.css`: `--sl-acento` (cor de destaque), `--sl-tinta` (texto e botão principal),
`--sl-grupo` / `--sl-interno` (superfícies), `--kit-fundo` e as fontes. Os componentes acompanham.

## Licença

O visual veio do painel do [Rito](https://github.com/matheusmongarde/rito) (MIT). Pode usar, mudar e vender
em outros projetos, desde que o arquivo `LICENSE` vá junto. As fontes seguem a OFL (`fontes/OFL.txt`).
