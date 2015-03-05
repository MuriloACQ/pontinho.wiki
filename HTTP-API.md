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

resposta: {sucesso || erro, MOTIVO}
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

* DISTRIBUIR CARTAS

```java
uri: /distribuir

parametros: {
    token: TOKEN,
    jogoId: IDJOGO
}

resposta: {cartas || erro, MOTIVO}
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

* COMPRAR CARTA

```java
uri: /comprar

parametros: {
    token: TOKEN,
    jogoId: JOGOID
}

resposta: {carta || erro, MOTIVO}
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