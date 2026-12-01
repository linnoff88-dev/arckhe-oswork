ï»¿# OSWork ê¢â¬â IA como sistema de trabalho

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


Curso completo no formato ARCKHÉ v2. Quatro trilhas, oito mêÂ³dulos, 48 têÂ³picos e kit de exercêÂ­cios.

- PortuguêÂªs: https://linnoff88-dev.github.io/arckhe-/
- EspaêÂ±ol: https://linnoff88-dev.github.io/arckhe-/es/
- English: https://linnoff88-dev.github.io/arckhe-/en/
- EdiêÂ§êÂ£o v5 planejada em repositêÂ³rio separado `linnoff88-dev/oswork-v5`; descoberta pedagêÂ³gica pendente.
- VersêÂ£o do projeto: 1.2.1
- Fontes revisadas: 20/09/2026, listadas em FONTES.md.

## Percurso

1. Modelos e critêÂ©rios de escolha.
2. Chat, Work e Desktop.
3. Terminal e Codex.
4. Pastas, Markdown e segredos.
5. AGENTS.md, Skills e memêÂ³ria.
6. Git e GitHub.
7. Telegram como interface.
8. VPS, supervisêÂ£o e recuperaêÂ§êÂ£o.

## Estudar localmente

Abra index.html ou execute `python3 -m http.server 8080` e acesse http://localhost:8080. O uso por HTTP mantêÂ©m uma origem comum para progresso entre pêÂ¡ginas. Em file:// o armazenamento entre pêÂ¡ginas varia por navegador. NêÂ£o hêÂ¡ backend, cadastro, biblioteca de interface remota nem chamadas de IA durante o estudo.

## Editar

ConteêÂºdo em `conteudo/modulos.py`, geraêÂ§êÂ£o em `scripts/build.py`. Depois de editar, execute:

```bash
python3 scripts/build.py
python3 scripts/build-locales.py
python3 scripts/validate.py
python3 materiais/bot/bot.py --self-test
```

O teste de navegador requer Playwright/Chromium e um servidor local. Configure `BASE_URL` e, se necessêÂ¡rio, `PLAYWRIGHT_PATH` antes de `node scripts/browser-test.cjs`. EvidêÂªncias temporêÂ¡rias ficam em `.verificacao/`, ignorada pelo Git.

## TraduêÂ§êÂµes v2

As trêÂªs ediêÂ§êÂµes possuem as mesmas 4 trilhas, 8 mêÂ³dulos e 48 têÂ³picos. O seletor de idioma mantêÂ©m a aula atual. Progresso, notas, dêÂºvidas e checklist sêÂ£o separados por idioma; as preferêÂªncias visuais sêÂ£o compartilhadas. Uma exportaêÂ§êÂ£o de jornada sêÂ³ pode ser importada no mesmo idioma.

`i18n/es.json` e `i18n/en.json` guardam traduêÂ§êÂµes revisêÂ¡veis, sem chamadas externas ao gerar pêÂ¡ginas. `scripts/build-locales.py` requer BeautifulSoup (`python3 -m pip install beautifulsoup4`). Para alteraêÂ§êÂµes de conteêÂºdo, extraia o catêÂ¡logo com `python3 scripts/localization.py`, atualize os dicionêÂ¡rios e gere novamente. A ferramenta opcional `scripts/translate.py es en` usa Groq, com chave carregada em runtime dos arquivos de configuraêÂ§êÂ£o locais indicados nas instruêÂ§êÂµes globais. NêÂ£o êÂ© necessêÂ¡ria para estudar ou publicar traduêÂ§êÂµes jêÂ¡ salvas. Interface e bot têÂªm dicionêÂ¡rios separados em `i18n/`. Se alterar os arquivos JS originais, atualize os êÂ­ndices com `node scripts/extract-js-strings.cjs` (requer TypeScript local, ou `TYPESCRIPT_PATH` apontando para a instalaêÂ§êÂ£o).

Execute tambêÂ©m `node scripts/browser-locales.cjs` para verificar os idiomas.

## Materiais

`materiais/oswork-kit.zip` contêÂ©m modelos e um bot de consulta determinêÂ­stico. O autoteste nêÂ£o usa credenciais nem rede. A conexêÂ£o real Telegram e a implantaêÂ§êÂ£o em uma VPS pertencem ao laboratêÂ³rio do aluno e devem ser verificadas no seu ambiente. NêÂ£o hêÂ¡ IA conectada ao bot base.

## Aprendizagem

Progresso por têÂ³pico, dêÂºvidas, grifos/notas, exportaêÂ§êÂ£o/importaêÂ§êÂ£o e preferêÂªncias persistem no navegador. O modo efêÂªmero mantêÂ©m a leitura quando armazenamento nêÂ£o estêÂ¡ disponêÂ­vel. Exporte a jornada antes de limpar dados do navegador.

## PublicaêÂ§êÂ£o

GitHub Pages, branch main e pasta raiz. Autoria: linnoff88-dev <linnoff88-dev@gmail.com>. As ediêÂ§êÂµes v2 e v5 sêÂ£o repositêÂ³rios independentes.


## VêÂ­deo completo

[Assistir ao curso com Nei](https://linnoff88-dev.github.io/arckhe-/videos/). IlustraêÂ§êÂµes, capêÂ­tulos e legendas. Produzido com [Explicavideos](https://linnoff88-dev.github.io/arckhe-/guia/).

<!-- ARCKHÉ-backlink:v1 -->
## Mais no ARCKHÉ AI

- [Ficha completa deste curso](https://www.ARCKHÉ AI/cursos/277-oswork-ia-como-sistema-de-trabalho/)
- [Guia: como aprender inteligêÂªncia artificial](https://www.ARCKHÉ AI/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.ARCKHÉ AI/cursos/)
<!-- /ARCKHÉ-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>