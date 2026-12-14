# Diff para Commit

Protótipo de uma ferramenta de terminal que recebe um diff (texto que mostra
as mudanças nos arquivos) e sugere uma mensagem de commit em uma linha.

Quando uma mudança atravessa várias camadas do projeto, pode ser difícil
resumir o que os arquivos alterados fazem em conjunto. A ferramenta ajuda a
descrever esse efeito para quem vai ler o histórico mais tarde. É voltada para
uso pessoal e para quem está começando a trabalhar com Git.

## Como usar

O comando para iniciar a ferramenta ainda está em definição. Com o programa
aberto, cole o diff no terminal e digite `FIM` em uma linha separada.

Exemplo de entrada com mudanças em dois arquivos:

```diff
--- a/src/cadastro.py
+++ b/src/cadastro.py
@@ -1,2 +1,2 @@
 def email_valido(email):
-    return "@" in email
+    return bool(email) and "@" in email

--- a/src/mensagens.py
+++ b/src/mensagens.py
@@ -1 +1 @@
-EMAIL_INVALIDO = "Erro no cadastro"
+EMAIL_INVALIDO = "Informe um e-mail válido"
FIM
```

Exemplo de saída:

```text
correção: trata e-mail vazio na validação e esclarece a mensagem de erro no cadastro
```

A saída segue o formato `classe: descrição`. A descrição tem cerca de
150 caracteres no máximo. O modelo escolhe uma das cinco classes:
`implementação`, `correção`, `remoção`, `refatoração` ou `teste`.

## Como funciona

1. O programa lê o diff linha a linha até encontrar `FIM`.
2. Ele combina uma instrução fixa com o diff e faz uma única chamada a um
   modelo de linguagem.
3. O modelo classifica a mudança e resume o efeito conjunto das alterações
   em uma descrição curta.
4. O programa imprime a mensagem e encerra.

## Fora do escopo

- Executar comandos do Git ou consultar contexto adicional do projeto.
- Processar vários diffs na mesma execução.
- Usar banco de dados, interface gráfica ou múltiplos modelos.

## Pendências do protótipo

- Avaliar quanto contexto do diff é necessário para gerar um resumo fiel.
- Definir o modelo e os parâmetros da chamada.
- Definir o tratamento de entrada vazia, falha na chamada e resposta fora
  do formato.
- Documentar os requisitos, a instalação e o comando de execução.
