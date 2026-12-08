# D5 Render — Pacote de idioma Português (PT-BR)

Pacote de tradução **não oficial** para o [D5 Render](https://www.d5render.com), feito para o recurso
*Preferências > Idioma > Install language packs*.

> Projeto da comunidade, sem vínculo com a D5. Tradução em andamento.

## Como instalar

1. No D5 Render, abra **Preferências > Idioma** e clique em **Install language packs**.
2. Cole o link abaixo e clique em **Install**:

```
https://raw.githubusercontent.com/mjordanlima/d5-render-pt-br/main/Portugues.zip
```

3. Selecione **Português** no seletor de idioma.

## Status

- 30 de 48 arquivos de texto traduzidos (renderização, fila, vídeo, equipe, tour, mensagens comuns).
- Pendentes: `QT`, `rightDock`, `leftDock`, `navigation`, `login`, `workspace`, `welcome`, `repository`,
  `shortcut`, `actionTips`, `aiAgent`, `aiFunctions`, `aiMaterial`, `aiUpscale`, `detection`, `pcg`,
  `roamingRender`, `styleStudio`.
- Textos ainda não traduzidos aparecem no idioma padrão.

## Estrutura

- `pt-br/` — arquivos JSON traduzidos (mesmas chaves do original; variáveis como `{count}` são preservadas).
- `Portugues.zip` / `Português.zip` — pacote pronto para instalar (pasta `Português/` com os JSON).

## Contribuir

Correções de termos são bem-vindas via issue ou pull request. Mantenha as chaves e as variáveis entre chaves
(`{date}`, `{count}`, `{Forward}`…) exatamente como no original.
