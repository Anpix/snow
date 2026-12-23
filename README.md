# Snow

Neve animada para páginas web: cai ao fundo, pousa no contorno das letras e no topo das caixas, e reage ao mouse. Um único arquivo HTML, sem dependências nem etapa de build.

## Como ver

Abra o `index.html` no navegador. A página começa sem neve, que se acumula com o tempo.

- Passe o mouse sobre a neve acumulada para espalhá-la.
- Faça círculos no ar para mexer os flocos que estão caindo.

## Como usar em outra página

1. Copie o `<script>` e as regras CSS `.neve-camada`, `.neve-fundo` e `.neve-frente` do `index.html`.
2. Deixe o conteúdo com `position: relative; z-index: 1`.
3. Marque onde a neve deve pousar:

```html
<h1 data-neve="texto">Pousa no contorno de cada letra</h1>
<div data-neve="caixa">Pousa na borda de cima</div>
```

## Ajustes

Ficam no objeto `CONFIG`, no início do script.

| Opção | Padrão | O que faz |
|---|---|---|
| `densidade` | `0.0011` | Flocos por pixel² da tela |
| `velocidade` | `1` | Velocidade da queda |
| `vento` | `0` | Deslocamento lateral, em px/s |
| `balanco` | `7` | Flutuação lateral lenta, em px/s |
| `alturaTexto` | `6` | Altura máxima da neve nas letras, em px |
| `alturaCaixa` | `7` | Altura máxima da neve nas caixas, em px |
| `acumulo` | `1` | Rapidez com que a neve enche |
| `forcaMouse` | `1` | Quanto o ar mexido pelo mouse arrasta os flocos |
| `raioMouse` | `0.1` | Área de ar que o mouse empurra (fração da altura da tela) |
| `redemoinho` | `2.5` | Força dos giros que ficam no ar |
| `calmaria` | `1.4` | Segundos para o ar se acalmar |
| `raioEspalhar` | `10` | Alcance do mouse sobre a neve acumulada, em px |
| `lancamento` | `0.3` | Parte da velocidade do mouse passada à neve espalhada |
| `tempoLancamento` | `1.2` | Segundos em que a neve recém-espalhada ignora o ar |
| `brilho` | `true` | Luzes suaves ao fundo |

## Como funciona

- **Três camadas `<canvas>`:** luzes e flocos atrás do conteúdo, neve acumulada na frente.
- **Ar:** um fluido simulado em uma grade grossa. O mouse empurra o ar, e os flocos são levados por ele com um pequeno atraso.
- **Superfícies:** o texto é redesenhado fora da tela para achar o primeiro pixel de cada coluna.
- **Acúmulo:** vem só dos flocos que pousam. A neve varrida pelo mouse volta a ser floco.

Com a opção do sistema de reduzir animações ligada, a neve aparece parada e já acumulada.

## Inspiração

Efeito inspirado na página de fim de ano de 2026 da [Starlink](https://starlink.com/). As técnicas e parte dos valores de ajuste vieram do estudo do efeito original; a implementação é própria e não inclui imagens nem marca do site. Projeto sem vínculo com a Starlink ou a SpaceX.
