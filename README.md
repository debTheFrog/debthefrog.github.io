# Gabriel Brasil · portfólio

*Personal portfolio website, in Portuguese and English. Plain HTML, CSS and JavaScript on GitHub Pages; the résumé PDFs are rebuilt from Overleaf by a GitHub Action.*

Habilidades técnicas: R, SQL (DuckDB), Python, Quarto, Git, Excel, LaTeX

Portfólio: [debthefrog.github.io](https://debthefrog.github.io/)

## O projeto

Este repositório contém o meu site de portfólio: um cartão de perfil, a formação e os projetos, cada um com uma janela de detalhes.

- Hospedagem: GitHub Pages, a partir da branch `main`
- Funcionamento: site estático em um único arquivo, sem backend, sem banco de dados e sem etapa de build
- Idiomas: português e inglês, trocados por um interruptor no canto superior esquerdo
- Currículo: escrito em LaTeX no Overleaf e recompilado automaticamente para o site

## Tecnologias

- HTML
- CSS
- JavaScript, sem bibliotecas
- LaTeX (Overleaf), para o currículo
- GitHub Actions, para atualizar o currículo

## Estrutura do repositório

### Página
- [index.html](index.html): estrutura, textos em português e inglês, estilos (`<style>`) e script (`<script>` no fim)
- [foto.jpg](foto.jpg): foto de perfil
- [img/mapa_reprovacao.png](img/mapa_reprovacao.png): capa do projeto de Chicago, gerada pelo relatório do [projeto](https://github.com/debTheFrog/chicago-food-inspections)
- [img/pesquisa.jpg](img/pesquisa.jpg): capa da iniciação científica

### Documentos
- [cv.pdf](cv.pdf) e [cv-en.pdf](cv-en.pdf): currículo em português e em inglês, gerados a partir do Overleaf
- [projeto-pibic.pdf](projeto-pibic.pdf): projeto de pesquisa da iniciação científica

### Automação
- [.github/workflows/curriculo.yml](.github/workflows/curriculo.yml): compila o currículo do Overleaf e atualiza os PDFs
- [.cv-versao-overleaf](.cv-versao-overleaf): versão do projeto no Overleaf que gerou os PDFs atuais

## Como eu trabalho neste repositório

1. Textos e seções são editados no [index.html](index.html). O português fica no próprio elemento; o inglês, no atributo `data-en`:
   ```html
   <h2 class="rotulo" data-en="About">Sobre</h2>
   ```
   Os atributos `data-en-label`, `data-en-alt` e `data-en-href` fazem o mesmo para o `aria-label`, o `alt` das imagens e o endereço dos links.
2. Estilos e interações também ficam no [index.html](index.html): o CSS no `<style>` do topo e o JavaScript no `<script>` do fim.
3. O currículo é editado só no Overleaf: `main.tex` em português e `cv-en.tex` em inglês. Os PDFs deste repositório não são trocados à mão, porque a automação os sobrescreve.
4. Os commits são feitos pelo RStudio, sempre com Pull antes, para trazer os commits automáticos do currículo.
5. Cada push na `main` é publicado pelo GitHub Pages em 1 a 2 minutos.

## Como o currículo se atualiza

```mermaid
flowchart LR
  overleaf["Overleaf<br/>main.tex e cv-en.tex"] -- "de hora em hora" --> action["GitHub Action<br/>curriculo.yml"]
  action -- "pdfLaTeX" --> pdfs["cv.pdf e cv-en.pdf"]
  pdfs -- "commit" --> pages["GitHub Pages<br/>debthefrog.github.io"]
```

- A Action consulta o projeto no Overleaf de hora em hora e só recompila quando ele mudou.
- O botão **Run workflow**, na aba Actions, recompila na hora, mesmo sem mudança.
- O acesso usa o Git do Overleaf, liberado pelo plano institucional da Unicamp, com o token guardado no secret `OVERLEAF_TOKEN`.
- Se o `cv-en.tex` não existir, só o currículo em português é atualizado.

## Rodar localmente

Abra o [index.html](index.html) no navegador. Não há nada para instalar nem compilar.

Para conferir a versão em inglês, clique no interruptor **EN**. O site guarda a escolha no `localStorage` do navegador; sem escolha guardada, segue a língua do navegador. Para voltar ao comportamento de primeira visita, rode no console do navegador (F12):

```js
localStorage.removeItem('idioma')
```

## Problemas comuns

#### Push recusado (`rejected`, `fetch first`)
- Causa: a automação fez um commit do currículo depois do último Pull.
- Solução: Pull no RStudio e Push de novo.

#### Action vermelha com `no git access`
- Causa: a conta dona do projeto no Overleaf está sem o plano da Unicamp, ou o projeto é de outra conta.
- Solução: vincular o e-mail `@unicamp.br` em Account Settings, sair e entrar de novo no Overleaf e rodar Run workflow.

#### Action vermelha com `Não achei um único arquivo principal`
- Causa: há mais de um `.tex` com `\documentclass` e o arquivo em inglês não se chama `cv-en.tex`.
- Solução: renomear o arquivo para `cv-en.tex` ou preencher `ARQUIVO_PRINCIPAL` no topo do [curriculo.yml](.github/workflows/curriculo.yml).

#### O currículo parou de atualizar sozinho
- Causa: o GitHub desliga as execuções agendadas de repositórios públicos depois de 60 dias sem atividade.
- Solução: reativar o workflow na aba Actions.

#### O site não mudou depois do push
- Causa: a publicação ainda está rodando, ou o navegador guardou a versão antiga.
- Solução: conferir o "pages build and deployment" na aba Actions e recarregar com Ctrl+F5.
