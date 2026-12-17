# Evidência 01 — Docker

- **Data:** 16/12/2026
- **Ambiente:** Ubuntu/WSL (`~/jornada-fullstack`) com Docker Desktop ativo

## Comandos executados e resultados

1. **Build da imagem e listagem:**
   ```bash
   docker build -t jornada-fullstack:v1 .
   docker images
   ```
   Imagem `jornada-fullstack:v1` construída a partir do `.dockerignore` e do `Dockerfile` *multi-stage* (`node:22-alpine` no estágio `build` e `nginx:1.27-alpine` no estágio final).

2. **Execução do container e teste HTTP:**
   ```bash
   docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1
   docker ps
   docker logs jornada-web
   curl -I http://localhost:18081
   ```
   Container `jornada-web` (`d12e3c48ebfb`) ativo em `127.0.0.1:18081->80/tcp`, com `nginx/1.27.5` em execução e resposta `HTTP/1.1 200 OK` (`Content-Length: 2572`).

3. **Verificação da página e ciclo de vida:**
   - **Navegador (`http://localhost:18081`):** página *Minha Jornada Full Stack* aberta no navegador exibindo os 11 módulos, 372h totais e busca por `React` retornando 2 módulos.
   - **Parada e reinício (`stop` / `start`):**
     ```bash
     docker stop jornada-web
     docker ps -a
     docker start jornada-web
     curl -I http://localhost:18081
     ```
     Com `docker stop jornada-web`, o container `d12e3c48ebfb` (`jornada-web`) ficou em `Exited (0)` no `docker ps -a` (parado, sem ser apagado). Com `docker start jornada-web`, voltou a rodar e `curl -I http://localhost:18081` respondeu novamente `HTTP/1.1 200 OK` (`nginx/1.27.5`).

## Explicações

- **Por que usar Node.js e Nginx em estágios diferentes:** o Node.js (`node:22-alpine`) é usado apenas no estágio de build (`npm ci` e `npm run build`) para gerar os arquivos finais em `dist/`. Em seguida, o Nginx (`nginx:1.27-alpine`) copia somente esses arquivos prontos para servir o site estático, mantendo a imagem final enxuta e sem ferramentas de construção.
- **Diferença entre imagem e container:** a **imagem** (`jornada-fullstack:v1`) é o pacote base imutável da aplicação; o **container** (`jornada-web`) é a instância criada a partir dessa imagem, que pode ser iniciada, parada ou removida.