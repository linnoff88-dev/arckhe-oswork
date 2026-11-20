# OSWork â€” IA como sistema de trabalho

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Curso completo no formato INEMA v2. Quatro trilhas, oito mÃ³dulos, 48 tÃ³picos e kit de exercÃ­cios.

- PortuguÃªs: https://inematds.github.io/oswork/
- EspaÃ±ol: https://inematds.github.io/oswork/es/
- English: https://inematds.github.io/oswork/en/
- EdiÃ§Ã£o v5 planejada em repositÃ³rio separado `inematds/oswork-v5`; descoberta pedagÃ³gica pendente.
- VersÃ£o do projeto: 1.2.1
- Fontes revisadas: 20/09/2026, listadas em FONTES.md.

## Percurso

1. Modelos e critÃ©rios de escolha.
2. Chat, Work e Desktop.
3. Terminal e Codex.
4. Pastas, Markdown e segredos.
5. AGENTS.md, Skills e memÃ³ria.
6. Git e GitHub.
7. Telegram como interface.
8. VPS, supervisÃ£o e recuperaÃ§Ã£o.

## Estudar localmente

Abra index.html ou execute `python3 -m http.server 8080` e acesse http://localhost:8080. O uso por HTTP mantÃ©m uma origem comum para progresso entre pÃ¡ginas. Em file:// o armazenamento entre pÃ¡ginas varia por navegador. NÃ£o hÃ¡ backend, cadastro, biblioteca de interface remota nem chamadas de IA durante o estudo.

## Editar

ConteÃºdo em `conteudo/modulos.py`, geraÃ§Ã£o em `scripts/build.py`. Depois de editar, execute:

```bash
python3 scripts/build.py
python3 scripts/build-locales.py
python3 scripts/validate.py
python3 materiais/bot/bot.py --self-test
```

O teste de navegador requer Playwright/Chromium e um servidor local. Configure `BASE_URL` e, se necessÃ¡rio, `PLAYWRIGHT_PATH` antes de `node scripts/browser-test.cjs`. EvidÃªncias temporÃ¡rias ficam em `.verificacao/`, ignorada pelo Git.

## TraduÃ§Ãµes v2

As trÃªs ediÃ§Ãµes possuem as mesmas 4 trilhas, 8 mÃ³dulos e 48 tÃ³picos. O seletor de idioma mantÃ©m a aula atual. Progresso, notas, dÃºvidas e checklist sÃ£o separados por idioma; as preferÃªncias visuais sÃ£o compartilhadas. Uma exportaÃ§Ã£o de jornada sÃ³ pode ser importada no mesmo idioma.

`i18n/es.json` e `i18n/en.json` guardam traduÃ§Ãµes revisÃ¡veis, sem chamadas externas ao gerar pÃ¡ginas. `scripts/build-locales.py` requer BeautifulSoup (`python3 -m pip install beautifulsoup4`). Para alteraÃ§Ãµes de conteÃºdo, extraia o catÃ¡logo com `python3 scripts/localization.py`, atualize os dicionÃ¡rios e gere novamente. A ferramenta opcional `scripts/translate.py es en` usa Groq, com chave carregada em runtime dos arquivos de configuraÃ§Ã£o locais indicados nas instruÃ§Ãµes globais. NÃ£o Ã© necessÃ¡ria para estudar ou publicar traduÃ§Ãµes jÃ¡ salvas. Interface e bot tÃªm dicionÃ¡rios separados em `i18n/`. Se alterar os arquivos JS originais, atualize os Ã­ndices com `node scripts/extract-js-strings.cjs` (requer TypeScript local, ou `TYPESCRIPT_PATH` apontando para a instalaÃ§Ã£o).

Execute tambÃ©m `node scripts/browser-locales.cjs` para verificar os idiomas.

## Materiais

`materiais/oswork-kit.zip` contÃ©m modelos e um bot de consulta determinÃ­stico. O autoteste nÃ£o usa credenciais nem rede. A conexÃ£o real Telegram e a implantaÃ§Ã£o em uma VPS pertencem ao laboratÃ³rio do aluno e devem ser verificadas no seu ambiente. NÃ£o hÃ¡ IA conectada ao bot base.

## Aprendizagem

Progresso por tÃ³pico, dÃºvidas, grifos/notas, exportaÃ§Ã£o/importaÃ§Ã£o e preferÃªncias persistem no navegador. O modo efÃªmero mantÃ©m a leitura quando armazenamento nÃ£o estÃ¡ disponÃ­vel. Exporte a jornada antes de limpar dados do navegador.

## PublicaÃ§Ã£o

GitHub Pages, branch main e pasta raiz. Autoria: inematds <inematds@gmail.com>. As ediÃ§Ãµes v2 e v5 sÃ£o repositÃ³rios independentes.


## VÃ­deo completo

[Assistir ao curso com Nei](https://inematds.github.io/oswork/videos/). IlustraÃ§Ãµes, capÃ­tulos e legendas. Produzido com [Explicavideos](https://inematds.github.io/explicavideos/guia/).

<!-- inema-backlink:v1 -->
## Mais no INEMA.CLUB

- [Ficha completa deste curso](https://www.inema.club/cursos/277-oswork-ia-como-sistema-de-trabalho/)
- [Guia: como aprender inteligÃªncia artificial](https://www.inema.club/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.inema.club/cursos/)
<!-- /inema-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>