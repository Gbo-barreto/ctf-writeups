# Nome da máquina / sala

| | |
|---|---|
| **Plataforma** | TryHackMe / HackTheBox / VulnHub |
| **Dificuldade** | Fácil / Média / Difícil |
| **Sistema** | Linux / Windows |
| **Data** | AAAA-MM-DD |
| **Temas** | ex.: enumeração web, SMB, SUID |

## Resumo

Duas ou três frases: qual era a falha principal e como cheguei ao root/admin.

## 1. Reconhecimento

```bash
nmap -sC -sV -oN nmap/inicial <IP>
```

O que o scan mostrou e quais portas/serviços chamaram atenção.

## 2. Enumeração

O que investiguei em cada serviço e por quê. Prints ajudam (salve em `img/`).

## 3. Acesso inicial

Qual vulnerabilidade usei, de onde veio a ideia (CVE, pesquisa, dica) e o passo a passo.

## 4. Escalação de privilégio

Como passei de usuário comum para root/administrador.

## 5. O que aprendi

- Ponto 1
- Ponto 2

## 6. Como corrigir

O que o administrador do sistema deveria fazer para fechar cada falha explorada (visão de defesa).

## Referências

- Links de CVEs, documentação e artigos que usei
