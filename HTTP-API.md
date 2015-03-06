### REQUISIÇÕES

* CADASTRO

```java
uri: /cadastro

parametros: {
    usuario: USUARIO,
    senha: SENHA
}

resposta: {sucesso || erro, MOTIVO}
```
* LOGIN

```java
uri: /login

parametros: {
    usuario: USUARIO,
    senha: SENHA
}

resposta: {token || erro, MOTIVO}
```

* CRIAR JOGO


```java
uri: /criar

parametros: {
    token: TOKEN,
    capacidade: NUMEROJOGADORES,
    fichas: NUMEROFICHAS,
    timeout: TIMEOUTMINUTOS
}

resposta: {jogoId || erro, MOTIVO}
```

* ENTRAR EM JOGO

```java
uri: /entrar

parametros: {
    token: TOKEN,
    jogoId: IDJOGO
}
```

* CONSULTAR STATUS DE JOGO

```java
uri: /status

parametros: {
    token: TOKEN,
    jogoId: IDJOGO
}

resposta: {status || erro, MOTIVO}
```

* SAIR DO JOGO

```java
uri: /sair

parametros: {
    token: TOKEN,
    jogoId: IDJOGO
}

resposta: {sucesso || erro, MOTIVO}
```

* ALTERAR JOGO

```java
uri: /alterar

parametros: {
    token: TOKEN,
    jogoId: IDJOGO,
    capacidade: NUMEROJOGADORES,
    fichas: NUMEROFICHAS,
    timeout: TIMEOUTMINUTOS
}

resposta: {sucesso || erro, MOTIVO}
```

* INICIAR JOGO

```java
uri: /iniciar

parametros: {
    token: TOKEN,
    jogoId: IDJOGO
}

resposta: {sucesso || erro, MOTIVO}
```

* LISTAR MEUS JOGOS

```java
uri: /jogos

parametros: {
    token: TOKEN,
    status: STATUS
}

resposta: {jogos || erro, MOTIVO}
```

* EXCLUIR JOGO

```java
uri: /excluir

parametros: {
    token: TOKEN,
    jogoId: JOGOID
}

resposta: {sucesso || erro, MOTIVO}
```

* EXCLUIR JOGO

```java
uri: /excluir

parametros: {
    token: TOKEN,
    jogoId: JOGOID
}

resposta: {sucesso || erro, MOTIVO}
```

* JOGAR CARTA

```java
uri: /jogar

parametros: {
    token: TOKEN,
    jogoId: JOGOID,
    carta: CARTAID
}

resposta: {sucesso || erro, MOTIVO}
```

* PAGAR FICHA

```java
uri: /pagar

parametros: {
    token: TOKEN,
    jogoId: JOGOID
}

resposta: {sucesso || erro, MOTIVO}
```


* CONSULTAR MAO

```java
uri: /mao

parametros: {
    token: TOKEN,
    jogoId: JOGOID
}

resposta: {cartas || erro, MOTIVO}
```

* OBTER JOGO

```java
uri: /jogo

parametros: {
    token: TOKEN,
    jogoId: JOGOID
}

resposta: {jogo || erro, MOTIVO}
```

* LOGOUT

```java
uri: /logout

parametros: {
    token: TOKEN
}

resposta: {sucesso || erro, MOTIVO}
```

* CONSULTA VITORIAS

```java
uri: /vitorias

parametros: {
    token: TOKEN
}

resposta: {vitorias || erro, MOTIVO}
```

### RESPOSTAS

```java
sucesso = "sucesso"

token = texto (ex.: "a2e63ee01401aaeca78be023dfbb8c59")

jogoId = int (ex.: 1020)

status = objeto javascript (ex.: {
    id: 1020,
    status: "aberto",
    jogadores: ["murilo", "thalita", "felipe"],
    capacidade: 4,
    timeout: 5
})

jogos = array de objetos javascript (ex.: [{id: 1020, status: 0}, {id:1030, status: 1}])

cartas = array de objetos javascript (ex.: [{id:"1_a", descricao: "A de ouros"}, {id:"1_10", descricao: "10 de ouros"}])

jogo = objeto javascript (ex.: {
    id: 1020,
    status: "jogando",
    resultado: null, //(texto)
    mesa: [{id:"1_7", descricao: "7 de ouros"}, {id:"1_8", descricao: "8 de ouros"}],
    minhaVez: true,
    vez: "murilo",
    jogadores: [{nome: "murilo", fichas: 13, cartas: 25}, {nome: "thalita", fichas: 15, cartas: 25}],
    montanteFichas: 2,
    timeout: [] //(nome de usuarios com timeout)
})

vitorias = int (ex.: 3)
```