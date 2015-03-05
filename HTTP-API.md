1. CADASTRO

```java
uri: /cadastro

parametros: {
    usuario: USUARIO,
    senha: SENHA
}

resposta: {sucesso || erro, MOTIVO}
```
2. LOGIN

```java
uri: /login

parametros: {
    usuario: USUARIO,
    senha: SENHA
}

resposta: {token || erro, MOTIVO}
```

3. CRIAR JOGO


```java
uri: /criar

parametros: {
    token: TOKEN,
    capacidade: NUMEROdeJOGADORES,
    timeout: TIMEOUTemMINUTOS
}

resposta: {jogoId || erro, MOTIVO}
```

4. ENTRAR EM JOGO

```java
uri: /entrar

parametros: {
    token: TOKEN,
    jogoId: IDdoJOGO
}

resposta: {sucesso || erro, MOTIVO}
```

5. SAIR DO JOGO

```java
uri: /sair

parametros: {
    token: TOKEN,
    jogoId: IDdoJOGO
}

resposta: {sucesso || erro, MOTIVO}
```

6. ALTERAR JOGO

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

7. INICIAR JOGO

```java
uri: /iniciar

parametros: {
    token: TOKEN,
    jogoId: IDdoJOGO
}

resposta: {sucesso || erro, MOTIVO}
```