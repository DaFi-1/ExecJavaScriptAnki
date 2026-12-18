# ExecJavaScriptAnki

Contrato para gerar cards HTML/JavaScript dinâmicos e interativos no **Anki** (compatível com **Anki Desktop** e **AnkiDroid/AnkiMobile**, evitando re-sorteio ao virar para o verso e evitando o erro *"O primeiro campo está vazio"*).

--- 
 
## 1. Templates do Tipo de Nota no Anki

### Front Template

```html
{{Frente}}
<div id="card-box"></div>

<script>
(() => {
  const box = document.getElementById("card-box");
  if (!box) return;

  const el = document.getElementById("card-js");
  if (!el) return;
  const code = el.getAttribute("data-run");
  if (!code) return;

  // Hash simples e rápido (djb2) do próprio código do card
  let hash = 5381;
  for (let i = 0; i < code.length; i++) {
    hash = ((hash << 5) + hash) + code.charCodeAt(i);
    hash = hash & 0xffffffff;
  }
  const autoId = (el.getAttribute("data-id") || "auto_" + (hash >>> 0).toString(36));
  const storageKey = "anki_lock_" + autoId;
  window.__lastCardId = autoId;

  const savedRaw = sessionStorage.getItem(storageKey);
  if (savedRaw) {
    try {
      const saved = JSON.parse(savedRaw);
      if (saved && saved.active) {
        box.innerHTML = saved.front;
        window.cardAnswer = saved.ans;
        return;
      }
    } catch (e) {}
  }

  window.cardAnswer = null;
  new Function("box", code)(box);

  sessionStorage.setItem(storageKey, JSON.stringify({
    active: true,
    front: box.innerHTML,
    ans: window.cardAnswer || ""
  }));
})();
</script>
```

### Back Template

```html
{{FrontSide}}

<hr id="answer">

<div id="card-answer"></div>
<div>{{Verso}}</div>

<script>
(() => {
  const el = document.getElementById("card-js");
  const code = el ? el.getAttribute("data-run") : "";

  let autoId = window.__lastCardId || (el ? el.getAttribute("data-id") : null);
  if (!autoId && code) {
    let hash = 5381;
    for (let i = 0; i < code.length; i++) {
      hash = ((hash << 5) + hash) + code.charCodeAt(i);
      hash = hash & 0xffffffff;
    }
    autoId = "auto_" + (hash >>> 0).toString(36);
  }

  const storageKey = autoId ? ("anki_lock_" + autoId) : null;

  let lock = null;
  if (storageKey) {
    try {
      lock = JSON.parse(sessionStorage.getItem(storageKey));
    } catch (e) {}
  }

  const box = document.getElementById("card-box");
  if (box && lock && lock.front) {
    box.innerHTML = lock.front;
  }

  const ansEl = document.getElementById("card-answer");
  const ans = (lock && lock.ans) || window.cardAnswer;
  if (ansEl && ans) {
    ansEl.innerHTML = ans;
  }

  if (storageKey) {
    sessionStorage.removeItem(storageKey);
  }
})();
</script>
```

---

## 2. Prompt para Qualquer LLM Gerar o Campo `{{Frente}}`

Copie e cole o bloco abaixo em qualquer LLM, preenchendo apenas `[DESCREVA AQUI O TIPO DE CARD]`:

```text
Você vai gerar **apenas** o código HTML para o campo `{{Frente}}` de um card interativo do Anki, seguindo obrigatoriamente todas as regras abaixo.

### Regras obrigatórias de estrutura e sintaxe
1. **Título visível no início:** Comece sempre com um texto curto e visível (ex.: `Titulo do card:`), para que o Anki não acuse *"O primeiro campo está vazio"*, seguido imediatamente de:
   `<span id="card-js" data-run="\n...\n"></span>`
2. **Escopo de execução:** O código dentro de `data-run` é executado com o argumento `box` (referência ao `<div id="card-box">`). Preencha `box.innerHTML` com a interface interativa da frente e defina `window.cardAnswer` com o HTML da resposta para o verso.
3. **Proibido quebrar o atributo HTML `data-run`:**
   - **Não** use aspas duplas (`"`) dentro do JavaScript de `data-run` (o atributo HTML usa `data-run="..."`).
   - **Não** use template literals com crase (`) dentro de `data-run`.
   - Use apenas **aspas simples (`'`)** e concatenação com **`+`**.
   - Se precisar inserir aspas simples dentro de strings HTML geradas pelo JS, use `\'` ou `&apos;`.
4. **Não use `sessionStorage` nem `window.__lastCardId` dentro de `data-run`:** O Front Template e o Back Template já cuidam do travamento (`lock`) e da restauração no PC e no celular.
5. **Interatividade e aleatoriedade:**
   - Sorteie valores, cenários ou ordens a cada execução.
   - Inclua elementos interativos (botões, seleção, limpeza e/ou conferência na própria frente) com `type="button"` e feedback claro.
   - Garanta que a resposta em `window.cardAnswer` corresponda exatamente ao caso sorteado naquela execução.
6. **Saída:** Retorne **somente** um bloco HTML pronto para colar no modo `<>` do campo `{{Frente}}`, sem explicações extras antes ou depois, a menos que eu peça.

### Exemplo mínimo de referência
<html-example>
Titulo do card:
<span id="card-js" data-run="
const itens = ['A', 'B', 'C', 'D'];
const alvo = itens[Math.floor(Math.random() * itens.length)];
const opcoes = [...itens].sort(() => Math.random() - 0.5);

window.cardAnswer = '<p>Resposta correta: <b>' + alvo + '</b></p>';

box.innerHTML =
  '<p>Selecione <b>' + alvo + '</b>:</p>' +
  '<div id=\'opts\' style=\'display:flex;gap:8px;justify-content:center;flex-wrap:wrap;\'></div>' +
  '<div id=\'fb\' style=\'margin-top:8px;font-weight:bold;\'></div>';

const optsDiv = document.getElementById('opts');
const fbEl = document.getElementById('fb');

opcoes.forEach(op => {
  const b = document.createElement('button');
  b.type = 'button';
  b.textContent = op;
  b.style.padding = '6px 12px';
  b.style.fontFamily = 'monospace';
  b.onclick = () => {
    fbEl.textContent = op === alvo ? 'Acertou!' : 'Errou! Correto: ' + alvo;
  };
  optsDiv.appendChild(b);
});
"></span>
</html-example>

### Tipo de card que eu quero agora
[DESCREVA AQUI O TIPO DE CARD]
```








