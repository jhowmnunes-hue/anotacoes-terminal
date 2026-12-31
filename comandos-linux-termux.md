# Cola de Comandos — Terminal (Linux / Termux)

## 1. Navegação e Pastas
* `pwd` — Mostra em qual pasta você está agora
* `ls` — Lista os arquivos e pastas do local atual
* `ls -la` — Lista tudo (incluindo arquivos ocultos e detalhes)
* `cd nome_da_pasta` — Entra em uma pasta
* `cd ..` — Volta uma pasta para trás
* `cd ~` — Vai direto para a pasta inicial (home)
* `mkdir nome_da_pasta` — Cria uma nova pasta

## 2. Arquivos
* `touch arquivo.js` — Cria um arquivo vazio
* `mv antigo.js novo.js` — Renomeia um arquivo (ou move para outra pasta)
* `cp origem.js copia.js` — Copia um arquivo
* `rm arquivo.js` — Apaga um arquivo *(cuidado: não vai para a lixeira)*
* `rm -r nome_da_pasta` — Apaga uma pasta e tudo dentro dela
* `cat arquivo.js` — Mostra o conteúdo do arquivo direto no terminal
* `clear` — Limpa a tela do terminal

## 3. Editor `nano`
* `nano arquivo.js` — Abre (ou cria) o arquivo para editar
* `Ctrl + O` → `Enter` — Salva o arquivo (Write Out)
* `Ctrl + X` — Sai do `nano` (se não salvou, aperte `Y` e depois `Enter`)

## 4. Executar e Compilar Código
* **JavaScript (Node.js):**
  `node arquivo.js`
* **Python:**
  `python arquivo.py`
* **C (compilar e depois rodar):**
  `gcc arquivo.c -o programa`
  `./programa`

## 5. Instalar / Atualizar no Termux
* `pkg update && pkg upgrade` — Atualiza os pacotes do Termux
* `pkg install nodejs` — Instala o Node.js (para rodar JS)
* `pkg install python` — Instala o Python
* `pkg install clang` — Instala compilador C/C++ (no Ubuntu/Debian costuma ser `gcc`)
