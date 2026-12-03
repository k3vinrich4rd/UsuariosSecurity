# Usuários com Spring Security
> 📘 Repositório de estudo · atividade do programa Catalisa (criptografia e segurança) · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Cadastro de usuários com senha criptografada via Spring Security (`SecurityConfig`)
- DTOs `UsuarioRequest`/`UsuarioResponse` e Bean Validation
- `ExceptionHandlerUsuario` para erros

## Stack
- Java 11 · Spring Boot 2.7.4 · Spring Security · JPA · PostgreSQL · Lombok · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `usuarios` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/com/example/usuariosSecurity/security/SecurityConfig.java`](src/main/java/com/example/usuariosSecurity/security/SecurityConfig.java) — segurança
- [`src/main/java/com/example/usuariosSecurity/service/UsuariosService.java`](src/main/java/com/example/usuariosSecurity/service/UsuariosService.java) — cadastro
- [`src/main/java/com/example/usuariosSecurity/model/dto/UsuarioResponse.java`](src/main/java/com/example/usuariosSecurity/model/dto/UsuarioResponse.java) — DTO de saída sem senha

## O que eu faria diferente hoje
- Usar Spring Security com JWT e senha com BCrypt, e guardar segredos em variáveis de ambiente.
- Cobrir com testes JUnit 5 + Mockito (e Testcontainers para o banco), em vez de testar só chamando a API na mão.
