## Introdução

Os comandos do Mando são iniciados pelo prefixo `--` desta forma:

```
--command_name *args
```

Certos comandos podem receber argumentos (`*args`) que serão processados no core do bot.

Para listar todos os comandos do Mando use o comando `--help`. Para saber mais sobre um determinado comando utilize o comando de ajuda seguido do nome do comando:

```
--help command_name
```

## Índice de comandos

- [ping](#ping)
- [roll](#roll)
- [random_meme](#random_meme)
- [quote](#quote)
- [random_quote](#random_quote)

# ping

O comando ping é um comando básico utilizado para testar a execução do bot. Se o serviço estiver executando corretamente o bot deve responder com `pong`.

Uso:

```
--ping
```

<hr />

# roll

O comando `roll` solicita ao Mando para que role um dado e diga o resultado. Por padrão Mando rolará um dado de seis lados, porém um valor poderá ser fornecido como argumento para informar mando que role um dado com mais lados.

Exemplos:

### Rola um dado de 20 lados
```
--roll 20
```

### Rola um dado de 100 lados
```
--roll 100
```

### Rola um dado comum de 6 lados
```
--roll
```

<hr />

# random_meme

Retorna uma imagem aleatória vinda de uma API externa.

**aliases**:
- `meme`

Uso:

```
--random_meme
```

```
--meme
```

<hr />

# quote

Salva uma mensagem.

**aliases**:

- `q`;
- `sq`;
- `save_quote`;

**Parâmetros**:

- `message` : `String` : **Obrigatório**

**Uso**:

```
--quote Melhor ser um guerreiro em um jardim do que jardineiro em uma guerra!
```

```
--q This is the way
```

<hr />

# random_quote

Retorna uma mensagem aleatória do banco de dados.

**aliases**:

- `rq`;
- `rquotes`;


**Uso**:

```
--random_quote
```

```
--rquote
```

```
--rq
```

<hr />


Exemplos de uso:

```
