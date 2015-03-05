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
    capacidade: NUMEROdeJOGADORES,
    timeout: TIMEOUTemMINUTOS
}

resposta: {jogoId || erro, MOTIVO}
```

* ENTRAR EM JOGO

```java
uri: /entrar

parametros: {
    token: TOKEN,
    jogoId: IDdoJOGO
}

resposta: {sucesso || erro, MOTIVO}
```

* SAIR DO JOGO

```java
uri: /sair

parametros: {
    token: TOKEN,
    jogoId: IDdoJOGO
}

resposta: {sucesso || erro, MOTIVO}
```

* ALTERAR JOGO

```java
uri: /alterar

parametros: {
    token: TOKEN,
    jogoId: IDdoJOGO,
    capacidade: NUMEROdeJOGADORES,
    timeout: TIMEOUTemMINUTOS
}

resposta: {sucesso || erro, MOTIVO}
```

* INICIAR JOGO

```java
uri: /iniciar

parametros: {
    token: TOKEN,
    jogoId: IDdoJOGO
}

resposta: {sucesso || erro, MOTIVO}
```