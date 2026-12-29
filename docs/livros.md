---
title: "Lista de livros"
layout: "single"
permalink: /docs/livros/
icon: fas fa-book
toc: true
---

<style>
  .badge {
    display: inline-block;
    padding: 0.28em 0.75em;
    font-size: 0.78rem;
    font-weight: 600;
    line-height: 1.2;
    border-radius: 50rem;
    margin-right: 0.35rem;
    vertical-align: middle;
  }
  .text-bg-success {
    background-color: #198754 !important;
    color: #ffffff !important;
  }
  .text-bg-primary {
    background-color: #0d6efd !important;
    color: #ffffff !important;
  }
  .text-bg-secondary {
    background-color: #495057 !important;
    color: #e9ecef !important;
  }
  .filtros-livros {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1.8rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--border-color, #333);
  }
  .btn-filtro {
    background: transparent;
    color: var(--text-color, #ccc);
    border: 1px solid var(--border-color, #444);
    padding: 0.4rem 1rem;
    border-radius: 20px;
    font-size: 0.85rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
  }
  .btn-filtro:hover,
  .btn-filtro.ativo {
    background-color: #198754;
    border-color: #198754;
    color: #ffffff;
  }
</style>

<div class="filtros-livros">
  <button type="button" class="btn-filtro ativo" data-filtro="todos">Todos (<span id="count-todos">0</span>)</button>
  <button type="button" class="btn-filtro" data-filtro="fisico">Apenas Físicos (<span id="count-fisico">0</span>)</button>
  <button type="button" class="btn-filtro" data-filtro="lido">Lidos (<span id="count-lido">0</span>)</button>
  <button type="button" class="btn-filtro" data-filtro="nao-lido">Não-Lidos (<span id="count-nao-lido">0</span>)</button>
</div>
<script>
(function () {
  function iniciarFiltros() {
    const content = document.querySelector(".content") || document.querySelector("article") || document.querySelector("main");
    if (!content) return;
    const blocos = [];
    let atual = null;
    Array.from(content.children).forEach(function (el) {
      if (el.tagName === "H2") {
        atual = { elementos: [el], tags: [] };
        blocos.push(atual);
      } else if (atual) {
        atual.elementos.push(el);
        el.querySelectorAll(".badge").forEach(function (b) {
          atual.tags.push(b.textContent.trim().toLowerCase());
        });
        if (el.tagName === "HR") atual = null;
      }
    });
    const setCount = function (id, val) {
      const el = document.getElementById(id);
      if (el) el.textContent = val;
    };
    setCount("count-todos", blocos.length);
    setCount("count-fisico", blocos.filter(function (b) { return b.tags.includes("físico"); }).length);
    setCount("count-lido", blocos.filter(function (b) { return b.tags.includes("lido"); }).length);
    setCount("count-nao-lido", blocos.filter(function (b) { return b.tags.includes("não-lido"); }).length);
    const botoes = document.querySelectorAll(".btn-filtro");
    botoes.forEach(function (btn) {
      btn.addEventListener("click", function () {
        const filtro = btn.getAttribute("data-filtro");
        botoes.forEach(function (b) { b.classList.remove("ativo"); });
        btn.classList.add("ativo");
        blocos.forEach(function (bloco) {
          let mostrar = true;
          if (filtro === "fisico") mostrar = bloco.tags.includes("físico");
          if (filtro === "lido") mostrar = bloco.tags.includes("lido");
          if (filtro === "nao-lido") mostrar = bloco.tags.includes("não-lido");
          bloco.elementos.forEach(function (el) {
            el.style.display = mostrar ? "" : "none";
          });
        });
        if (window.tocbot && typeof window.tocbot.refresh === "function") {
          window.tocbot.refresh();
        }
      });
    });
  }
  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", iniciarFiltros);
  } else {
    iniciarFiltros();
  }
})();
</script>

Aqui tô tentando basicamente fazer uma lista mais bonitinha de todos os livros que tenho aqui, junto com uma historinha boba do porquê eu tenho ele, também pra manter o controle!!

## 1984
![1984](/assets/img/livros/lista/capa_do_livro_1984.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** George Orwell  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## 20,000 Leagues Under the Sea
![20,000 Leagues Under the Sea](/assets/img/livros/lista/capa_do_livro_20_000_leagues_under_the_sea.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Jules Verne  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## 2001: Uma Odisseia no Espaço
![2001: Uma Odisseia no Espaço](/assets/img/livros/lista/capa_do_livro_2001_uma_odisseia_no_espaco_1.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Arthur C. Clarke  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Arte da Guerra
![A Arte da Guerra](/assets/img/livros/lista/capa_do_livro_a_arte_da_guerra_a_obra_prima_de_cada_autor.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Sun Tzu  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Arte da Prudência
![A Arte da Prudência](/assets/img/livros/lista/capa_do_livro_a_arte_da_prudencia_a_obra_prima_de_cada_autor_05.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Baltasar Gracián  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Doutrina de Buda
![A Doutrina de Buda](/assets/img/livros/lista/capa_do_livro_a_doutrina_de_buda.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Bukkyo Dendo Kyokai  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Ética Protestante e o Espírito do Capitalismo
![A Ética Protestante e o Espírito do Capitalismo](/assets/img/livros/lista/capa_do_livro_a_etica_protestante_e_o_espirito_do_capitalismo_a_obra_prima_de_cada_autor_49.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Max Weber  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Filosofia do I Ching
![A Filosofia do I Ching](/assets/img/livros/lista/capa_do_livro_a_filosofia_do_i_ching.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Wu Jing-Nuan  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Hora da Estrela
![A Hora da Estrela](/assets/img/livros/lista/capa_do_livro_a_hora_da_estrela.avif){: .w-25 .left .shadow .rounded-10}

**Autora:** Clarice Lispector  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-primary">Lido</span>

Maravilhoso, preciso ler mais dela, demorei um pouco pq é um estilo de leitura diferente do que tô acostumado, mas depois que acostumei foi bem fluido

<div style="clear: both;"></div>

---

## A Mão Esquerda da Escuridão
![A Mão Esquerda da Escuridão](/assets/img/livros/lista/capa_do_livro_a_mao_esquerda_da_escuridao.avif){: .w-25 .left .shadow .rounded-10}

**Autora:** Ursula K. Le Guin  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Comprado na estante virtual e ele se desintegrou na minha mão, falta restaurar e ler tudo de novo pois me esqueci de boa parte.

<div style="clear: both;"></div>

---

## A Máquina do Tempo
![A Máquina do Tempo](/assets/img/livros/lista/capa_do_livro_a_maquina_do_tempo.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** H. G. Wells  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-primary">Lido</span>

Muito legal caranguejos e bichos malucos, também é bem bonito

<div style="clear: both;"></div>

---

## A Metamorfose
![A Metamorfose](/assets/img/livros/lista/capa_do_livro_a_metamorfose.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Franz Kafka  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Morte de Ivan Ilitch
![A Morte de Ivan Ilitch](/assets/img/livros/lista/capa_do_livro_a_morte_de_ivan_ilitch_nano_8.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Liev Tolstói  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Sabedoria da Natureza
![A Sabedoria da Natureza](/assets/img/livros/lista/capa_do_livro_a_sabedoria_da_natureza.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** C. S. Lewis  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## A Tigela e o Bastão
![A Tigela e o Bastão](/assets/img/livros/lista/capa_do_livro_a_tigela_e_o_bastao.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Arthur C. Clarke  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Admirável Mundo Novo
![Admirável Mundo Novo](/assets/img/livros/lista/capa_do_livro_admiravel_mundo_novo.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Aldous Huxley  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## All Tomorrows
![All Tomorrows](/assets/img/livros/lista/capa_do_livro_all_tomorrows.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** C. M. Kosemen  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Antes que o Café Esfrie 2: Novas e Emocionantes Viagens no Tempo
![Antes que o Café Esfrie 2](/assets/img/livros/lista/capa_do_livro_antes_que_o_cafe_esfrie_2_novas_e_emocionantes_viagens_no_tempo_antes_que_o_cafe_esfrie_2.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Toshikazu Kawaguchi  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Antropoceno: Notas sobre a vida na Terra
![Antropoceno](/assets/img/livros/lista/capa_do_livro_antropoceno.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** John Green  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## As Cavernas de Aço (Série Robôs #1)
![As Cavernas de Aço](/assets/img/livros/lista/capa_do_livro_as_cavernas_de_aco_robos_1.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Isaac Asimov  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## As Crônicas Marcianas
![As Crônicas Marcianas](/assets/img/livros/lista/capa_do_livro_as_cronicas_marcianas_mundos_da_ficcao_cientifica_16.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Ray Bradbury  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Astrofísica para Apressados
![Astrofísica para Apressados](/assets/img/livros/lista/capa_do_livro_astrofisica_para_apressados.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Neil deGrasse Tyson  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Blade Runner: Androides Sonham com Ovelhas Elétricas?
![Blade Runner](/assets/img/livros/lista/capa_do_livro_blade_runner.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Philip K. Dick  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Caramuru
![Caramuru](/assets/img/livros/lista/capa_do_livro_caramuru.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Frei José de Santa Rita Durão  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Cosmos
![Cosmos](/assets/img/livros/lista/capa_do_livro_cosmos.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Carl Sagan  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Declínio de um Homem
![Declínio de um Homem](/assets/img/livros/lista/capa_do_livro_declinio_de_um_homem.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Osamu Dazai  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Dentro do Teatro de Marionetes
![Dentro do Teatro de Marionetes](/assets/img/livros/lista/capa_do_livro_dentro_do_teatro_de_marionetes.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Heinrich von Kleist  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Diva
![Diva](/assets/img/livros/lista/capa_do_livro_diva.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** José de Alencar  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Do Contrato Social
![Do Contrato Social](/assets/img/livros/lista/capa_do_livro_do_contrato_social_a_obra_prima_de_cada_autor_46.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Jean-Jacques Rousseau  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Drácula
![Drácula](/assets/img/livros/lista/capa_do_livro_dracula.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Bram Stoker  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Duna (Crônicas de Duna #1)
![Duna](/assets/img/livros/lista/capa_do_livro_duna_cronicas_de_duna_1.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Frank Herbert  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Messias de Duna (Crônicas de Duna #2)
![Messias de Duna](/assets/img/livros/lista/capa_do_livro_messias_de_duna_cronicas_de_duna_2.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Frank Herbert  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Filhos de Duna (Crônicas de Duna #3)
![Filhos de Duna](/assets/img/livros/lista/capa_do_livro_filhos_de_duna.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Frank Herbert  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Imperador Deus de Duna (Crônicas de Duna #4)
![Imperador Deus de Duna](/assets/img/livros/lista/capa_do_livro_imperador_deus_de_duna_cronicas_de_duna_4.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Frank Herbert  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Imperador Deus de Duna (Edição Alternativa)
![Imperador Deus de Duna](/assets/img/livros/lista/capa_do_livro_imperador_deus_de_duna.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Frank Herbert  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Hereges de Duna (Crônicas de Duna #5)
![Hereges de Duna](/assets/img/livros/lista/capa_do_livro_hereges_de_duna_duna_5.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Frank Herbert  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Elogio da Loucura
![Elogio da Loucura](/assets/img/livros/lista/capa_do_livro_elogio_da_loucura.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Erasmo de Rotterdam  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Encontro com Rama
![Encontro com Rama](/assets/img/livros/lista/capa_do_livro_encontro_com_rama.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Arthur C. Clarke  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Forward
![Forward](/assets/img/livros/lista/capa_do_livro_forward.avif){: .w-25 .left .shadow .rounded-10}

**Autores:** Blake Crouch, Veronica Roth, N. K. Jemisin, Paul Tremblay, Amor Towles & Andy Weir  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Frankenstein (Edição de Luxo Ilustrada — Estúdio MinaLima)
![Frankenstein MinaLima](/assets/img/livros/lista/capa_do_livro_frankenstein_edicao_de_luxo_ilustrada_e_com_elementos_interativos_do_estudio_minalima.avif){: .w-25 .left .shadow .rounded-10}

**Autora:** Mary Shelley  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Um dos gratuitos da CLIPE, gostei bastante do filme e quero muito saber as coisas que não entraram nele, além disso a edição é muito linda, algumas avarias na lombada mas de resto tá perfeito.

<div style="clear: both;"></div>

---

## Fundação e Império
![Fundação e Império](/assets/img/livros/lista/capa_do_livro_fundacao_e_imperio.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Isaac Asimov  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Guerra Mundial Z
![Guerra Mundial Z](/assets/img/livros/lista/capa_do_livro_guerra_mundial_z.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Max Brooks  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## I, Robot (Short Stories)
![I, Robot](/assets/img/livros/lista/capa_do_livro_i_robot_short_stories.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Isaac Asimov  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Memórias Póstumas de Brás Cubas
![Memórias Póstumas de Brás Cubas](/assets/img/livros/lista/capa_do_livro_memorias_postumas_de_bras_cubas.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Machado de Assis  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Neuromancer (Trilogia do Sprawl #1)
![Neuromancer](/assets/img/livros/lista/capa_do_livro_neuromancer_trilogia_do_sprawl_1.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** William Gibson  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Count Zero (Trilogia do Sprawl #2)
![Count Zero](/assets/img/livros/lista/capa_do_livro_count_zero_trilogia_do_sprawl_2.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** William Gibson  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Mona Lisa Overdrive (Trilogia do Sprawl #3)
![Mona Lisa Overdrive](/assets/img/livros/lista/capa_do_livro_mona_lisa_overdrive_trilogia_do_sprawl_3.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** William Gibson  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## O Anticristo
![O Anticristo](/assets/img/livros/lista/capa_do_livro_o_anticristo_a_obra_prima_de_cada_autor_50.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Friedrich Nietzsche  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## O Castelo
![O Castelo](/assets/img/livros/lista/capa_do_livro_o_castelo_a_obra_prima_de_cada_autor.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Franz Kafka  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## O Despertar de Tudo: Uma Nova História da Humanidade
![O Despertar de Tudo](/assets/img/livros/lista/capa_do_livro_o_despertar_de_tudo.avif){: .w-25 .left .shadow .rounded-10}

**Autores:** David Graeber & David Wengrow  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Mais um dos gratuitos da CLIPE, quero muito saber os contrapontos que esse livro faz ao Harari, recomendação do Pirula no maldito debate com o Eberlin.

<div style="clear: both;"></div>

---

## O Dia do Curinga
![O Dia do Curinga](/assets/img/livros/lista/capa_do_livro_o_dia_do_curinga.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Jostein Gaarder  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Livrinho de filosofia que parece ser interessante, tanto que comprei uma versão dele em inglês sem saber!!

<div style="clear: both;"></div>

---

## O Estrangeiro
![O Estrangeiro](/assets/img/livros/lista/capa_do_livro_o_estrangeiro.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Albert Camus  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-primary">Lido</span>

Livro bem pequenininho que te destrói bem facilmente.

<div style="clear: both;"></div>

---

## O Fim da Eternidade
![O Fim da Eternidade](/assets/img/livros/lista/capa_do_livro_o_fim_da_eternidade.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Isaac Asimov  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Asimov sempre é bem legal, tava na clipe, mas no momento não tenho mais! Foi presente para uma luce bem legal

<div style="clear: both;"></div>

---

## O Fim da Infância
![O Fim da Infância](/assets/img/livros/lista/capa_do_livro_o_fim_da_infancia.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Arthur C. Clarke  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

<div style="clear: both;"></div>

---

## O Guarani
![O Guarani](/assets/img/livros/lista/capa_do_livro_o_guarani_a_obra_prima_de_cada_autor_17.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** José de Alencar  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## O Guia do Mochileiro das Galáxias
![O Guia do Mochileiro das Galáxias](/assets/img/livros/lista/capa_do_livro_o_guia_do_mochileiro_das_galaxias_o_guia_do_mochileiro_das_galaxias_1.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Douglas Adams  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-primary">Lido</span>

Um dos meus primeiros livros que consigo me lembrar, muito divertido e importante pra mim, mesmo sendo um livro engraçadinho

<div style="clear: both;"></div>

---

## O Hobbit
![O Hobbit](/assets/img/livros/lista/capa_do_livro_o_hobbit.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** J. R. R. Tolkien  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-primary">Lido</span>

Pra mim é simplesmente mágico, muito lindo e ainda veio com o poster do mapa de Valfenda

<div style="clear: both;"></div>

---

## O Senhor dos Anéis
![O Senhor dos Anéis](/assets/img/livros/lista/capa_do_livro_o_senhor_dos_aneis_o_senhor_dos_aneis.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** J. R. R. Tolkien  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## O Médico e o Monstro
![O Médico e o Monstro](/assets/img/livros/lista/capa_do_livro_o_medico_e_o_monstro.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Robert Louis Stevenson  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## O Sol é para Todos
![O Sol é para Todos](/assets/img/livros/lista/capa_do_livro_o_sol_e_para_todos.avif){: .w-25 .left .shadow .rounded-10}

**Autora:** Harper Lee  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## O Último Teorema de Fermat
![O Último Teorema de Fermat](/assets/img/livros/lista/capa_do_livro_o_ultimo_teorema_de_fermat.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Simon Singh  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Sinais de Esperança
![Sinais de Esperança](/assets/img/livros/lista/capa_do_livro_sinais_de_esperanca.avif){: .w-25 .left .shadow .rounded-10}

**Autora:** Joanna Macy  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Solaris
![Solaris](/assets/img/livros/lista/capa_do_livro_solaris.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Stanisław Lem  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Star Wars: A Velha República - Revan
![Star Wars: Revan](/assets/img/livros/lista/capa_do_livro_star_wars_a_velha_republica_revan_legends.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Drew Karpyshyn  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Star Wars: A Test of Courage (The High Republic)
![Star Wars: A Test of Courage](/assets/img/livros/lista/capa_do_livro_star_wars_a_test_of_courage_the_high_republic.avif){: .w-25 .left .shadow .rounded-10}

**Autora:** Justina Ireland  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Star Wars: Into the Dark (The High Republic)
![Star Wars: Into the Dark](/assets/img/livros/lista/capa_do_livro_star_wars_into_the_dark_the_high_republic.avif){: .w-25 .left .shadow .rounded-10}

**Autora:** Claudia Gray  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Star Wars: The Rising Storm (The High Republic)
![Star Wars: The Rising Storm](/assets/img/livros/lista/capa_do_livro_star_wars_the_rising_storm.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Cavan Scott  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Heir to the Empire (Star Wars: The Thrawn Trilogy #1)
![Heir to the Empire](/assets/img/livros/lista/capa_do_livro_heir_to_the_empire_star_wars_the_thrawn_trilogy_1.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Timothy Zahn  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## The Call of Cthulhu
![The Call of Cthulhu](/assets/img/livros/lista/capa_do_livro_the_call_of_cthulhu.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** H. P. Lovecraft  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## The First Three Minutes
![The First Three Minutes](/assets/img/livros/lista/capa_do_livro_the_first_three_minutes.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Steven Weinberg  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## The Odyssey
![The Odyssey](/assets/img/livros/lista/capa_do_livro_the_odyssey.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Homero  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## The Picture of Dorian Gray
![The Picture of Dorian Gray](/assets/img/livros/lista/capa_do_livro_the_picture_of_dorian_gray.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Oscar Wilde  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Triste Fim de Policarpo Quaresma
![Triste Fim de Policarpo Quaresma](/assets/img/livros/lista/capa_do_livro_triste_fim_de_policarpo_quaresma_a_obra_prima_de_cada_autor_23.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Lima Barreto  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Um Cântico para Leibowitz
![Um Cântico para Leibowitz](/assets/img/livros/lista/capa_do_livro_um_cantico_para_leibowitz.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Walter M. Miller Jr.  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Uma Breve História do Tempo
![Uma Breve História do Tempo](/assets/img/livros/lista/capa_do_livro_uma_breve_historia_do_tempo.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Stephen Hawking  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Vidas Secas
![Vidas Secas](/assets/img/livros/lista/capa_do_livro_vidas_secas.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Graciliano Ramos  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---

## Vigiar e Punir
![Vigiar e Punir](/assets/img/livros/lista/capa_do_livro_vigiar_e_punir.avif){: .w-25 .left .shadow .rounded-10}

**Autor:** Michel Foucault  
<span class="badge rounded-pill text-bg-success">Físico</span> <span class="badge rounded-pill text-bg-secondary">Não-Lido</span>

Adicione suas anotações sobre este livro aqui.

<div style="clear: both;"></div>

---
