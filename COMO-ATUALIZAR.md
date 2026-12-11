# Como atualizar o simulado-faetec

Simulado de treino para a FAETEC (técnico integrado): BANCO de 200 questões
originais (100 Português + 100 Matemática); cada tentativa sorteia 40
(20 + 20, estratificado por tema, sem repetição) via `sortearDisciplina()`
+ `montarQuiz()`. Questões de no estilo das provas COSEAC/UFF 2025.1 e 2026.1
(Edital 04). Motor copiado do `simulado-quimica` (com OK do dono), conteúdo
trocado. Tempo: 3h30 (`LIMITE_SEG = 210 * 60`). Chaves de histórico:
`simulado_faetec_log_v1` / `simulado_faetec_sessao_v1`.

**Ainda não publicado.** Publicar no GitHub Pages (repo sugerido:
`maximojota-hue/simulado-faetec`) é passo posterior, só com o OK do dono,
seguindo o `GUIA-SIMULADOS.md` §9.

## Arquivos

| Arquivo | O que é |
|---|---|
| `simulado.html` | **A fonte.** Todo o conteúdo (questões, aulas, figuras SVG) está aqui. É o único que você precisa editar. |
| `index.html` | Cópia de `simulado.html` que o GitHub Pages serve. **Não edite** — gerado na publicação. (Ainda não existe: nasce na 1ª publicação.) |
| `verificar.js` | Valida o banco de questões. |
| `publicar.sh` | Valida, sincroniza, gera o ZIP, envia e espera o Pages. Só com OK do dono. |
| `LEIA-ME.txt`, `ABRIR-SIMULADO.bat` | Instruções e atalho para quem baixa o ZIP. |

## Regra de ouro

**Edite SOMENTE `simulado.html`.** Nunca mexa em `index.html` — ele é
sobrescrito a cada publicação.

## Onde está o conteúdo

Dentro de `simulado.html`, no `<script>`, nesta ordem:

```js
const SVG_TRIANGULO = ` ... `;  // figuras (SVG_PLANO, SVG_GRAFICO, SVG_CUBO, SVG_GRAFICO2, SVG_PLANO2)
const QUESTIONS = [ ... ];      // o banco de questões (200)
const LICOES = { ... };         // as aulas (13)
```

As constantes `SVG_*` precisam vir **antes** de `QUESTIONS`.

### Formato de cada questão

```js
{
  tema: "Matemática · Porcentagem",   // prefixo separa o resultado por disciplina
  enunciado: "Pergunta aqui?",
  figura: SVG_GRAFICO,                // opcional: constante SVG_*
  conceito: "A regra que resolve. 🧠 Bizu: o macete.",
  licao: "porcentagem",               // id de uma aula em LICOES
  alternativas: [
    {t: "Texto da correta.", ok: true,  porque: "Por que está certa (min. 25 caracteres)."},
    {t: "Uma errada.",       ok: false, porque: "O erro específico dela."},
    // ... 5 alternativas, exatamente 1 com ok: true
  ]
}
```

Regras que o validador cobra:

1. Exatamente **1** alternativa com `ok: true` por questão.
2. **5** alternativas (a prova real tem 4; aqui é o padrão da casa).
3. **Toda** alternativa com `porque` de pelo menos 25 caracteres.
4. `tema`, `enunciado` e `conceito` (≥ 40 caracteres, com "🧠 Bizu:") obrigatórios.
5. Se a questão tem `licao`, esse id precisa existir em `LICOES`.
6. Não repetir `enunciado`. Corretas escritas na letra **a** (o motor embaralha).

## Passo a passo para atualizar

```bash
cd <pasta do simulado>

# 1. edite o simulado.html (questões, textos, aulas)

# 2. valide antes de qualquer publicação
node verificar.js simulado.html

# 3. confira o gabarito de Matemática recomputando as contas
#    (o validador checa estrutura, não conteúdo)

# 4. publique SOMENTE com o OK do dono
bash publicar.sh "Descreva aqui o que mudou"
```

## Cuidados

- **Sorteio:** cada tentativa sorteia 40 questões do banco de 200
  (20 Português + 20 Matemática, cota proporcional por tema, sem
  repetição). Reiniciar = novo sorteio. As corretas estão todas na
  letra "a" no arquivo; `montarQuiz()` sorteia a posição a cada
  tentativa (distribuição equilibrada entre as 5 letras). Não remova
  `sortearDisciplina()` nem `montarQuiz()`. Contadores e resultado usam
  `QUIZ.length` (40 sorteadas), não `QUESTIONS.length` (banco).
- **Campo novo em uma questão:** `montarQuiz()` reconstrói a questão campo
  a campo (`tema`, `enunciado`, `figura`, `estrutura`, `conceito`, `licao`,
  `alternativas`). Campo fora dessa lista some depois do 1º sorteio.
- **Figuras:** só SVG embutido, nunca imagem de IA. `viewBox` largo (440),
  sem acentos nos `<text>` (use entidades HTML), cores do guia §5.
- **Questões novas:** originais, no estilo/temas da banca. Não copiar
  enunciados nem textos-base das provas oficiais.
- **Não use Internet Explorer** para abrir: a tela fica em branco.
