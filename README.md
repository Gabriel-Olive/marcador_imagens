# Pointly — Marcador de Imagens

Aplicação web para marcar, numerar e destacar pontos em imagens (fotos, prints de modelos 3D/CAD, etc.) e exportar o resultado como PNG.

**Acesse:** https://gabriel-olive.github.io/marcador_imagens/

Funciona direto no navegador, sem instalação e sem servidor: tudo é processado localmente, nenhuma imagem é enviada para a internet.

---

## Funcionalidades

### Carregar imagem
- **Escolher imagem**: abre um arquivo do computador/celular.
- **Tirar foto**: abre a câmera (no celular).
- **Colar imagem** ou **Ctrl+V**: cola uma imagem da área de transferência.
- **Arrastar e soltar** um arquivo sobre a área da imagem.

A imagem é exibida inteira na tela, mantendo a proporção.

### Ferramentas de marcação
| Ferramenta | Como usar |
|---|---|
| **Balão** | Clique no ponto desejado. O balão nasce afastado, com uma seta apontando para o ponto. |
| **Círculo** | Clique no ponto desejado. Cria um círculo numerado. |
| **Retângulo** | Arraste para desenhar uma área de destaque. |
| **Seta** | Arraste do início até a ponta da seta. |

- Balões e círculos são **numerados automaticamente** (1, 2, 3…).
- Arraste qualquer marcação para movê-la.
- No balão, arraste o **balão** para mover só o texto; arraste a **ponta da seta** para reposicioná-la na peça.
- Retângulo e seta selecionados mostram alças para redimensionar / mover as pontas.

### Lista de marcações (lateral)
- Lista todas as marcações na ordem.
- **Descrição** editável em cada balão/círculo (aceita várias linhas).
- Trocar o tipo (Balão ↔ Círculo) e ligar/desligar a **Seta** de cada marcador.
- **↑ / ↓** reordenam e renumeram (o prefixo "N-" da descrição acompanha).
- **✕** exclui a marcação.

### Aparência
- **Cor**: cor da marcação. Com algo selecionado, altera só a marcação selecionada; sem seleção, define a cor das próximas.
- **Texto e contorno**: cor do texto e dos contornos (ajuda a destacar sobre qualquer fundo).
- **Círculo**: tamanho dos círculos. **Fonte**: tamanho do texto.

### Zoom e navegação
- Botões **− / 100% / +** no canto superior direito da imagem (100% volta à visão inteira).
- **Ctrl + roda do mouse** ou pinça no touchpad/celular.
- Com zoom, arraste o fundo (ou use o botão do meio do mouse) para navegar.

### Recortar
**Recortar** → arraste sobre a área a manter → **Aplicar recorte** (ou Enter). As marcações se ajustam; as que ficarem totalmente fora são removidas.

### Exportar
- **Salvar imagem**: baixa um PNG.
- **Copiar imagem**: copia o PNG para a área de transferência.

A exportação sai na **resolução original** da imagem (até 4096 px no lado maior), sempre inteira, independente do zoom.

### Desfazer
**Desfazer** ou **Ctrl+Z** — vale para marcações, recorte e troca de imagem (até 100 passos).

---

## Atalhos de teclado

| Tecla | Ação |
|---|---|
| Ctrl+V | Colar imagem |
| Ctrl+Z | Desfazer |
| Delete / Backspace | Excluir marcação selecionada |
| Esc | Desmarcar / cancelar recorte / sair do campo de texto |
| Enter | Aplicar recorte (no modo recorte) |
| Ctrl + roda do mouse | Zoom |

---

## Instalar como aplicativo (PWA)

Pelo link do GitHub Pages, o navegador oferece **Instalar app** (Chrome/Edge: ícone na barra de endereço; Android: menu ⋮ → *Instalar app*; iPhone: Compartilhar → *Adicionar à Tela de Início*). Depois de aberto uma vez, funciona **offline**.

> Após uma atualização, pode ser preciso recarregar a página uma ou duas vezes para ver a versão nova.

---

## Estrutura do projeto

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Aplicação completa (HTML, CSS e JavaScript, sem dependências) |
| `manifest.webmanifest` | Configuração do app instalável |
| `sw.js` | Service worker (cache para uso offline) |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Ícones do app |

### Notas técnicas
- A edição usa um **SVG** com camadas: imagem de fundo, marcações, alças de seleção e sobreposições (recorte/pré-visualização).
- A área de edição tem no máximo 1200×900 unidades; a imagem original é guardada em até 4096 px para a exportação em alta resolução.
- Interação via **Pointer Events** (mouse, caneta e toque com o mesmo código).
- O service worker usa estratégia *rede primeiro*: online sempre busca a versão mais nova; offline usa o cache.

### Rodar localmente
Basta abrir o `index.html` no navegador. O modo app/offline só funciona via HTTPS ou `localhost` (ex.: `python -m http.server` na pasta e acessar `http://localhost:8000`).

### Publicação
O site é publicado pelo **GitHub Pages** a partir da branch `main`: cada push atualiza o site em alguns minutos.
