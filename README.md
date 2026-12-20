# MemorizeClipe

Plataforma para fotógrafos e videomakers entregarem galerias, receberem a seleção do cliente e venderem fotos extras.

**[memorizeclipe.com](https://memorizeclipe.com)** · 2k de cadastros · mais de 650 usuários ativos por mês

![Painel do fotógrafo e galeria do cliente no celular](telas/visao-geral.jpg)

> O código é privado. Este repositório apresenta o produto.

## O que faz

- **Galeria do cliente:** álbum com a identidade do fotógrafo, acesso por PIN e seções.
- **Seleção de fotos:** o cliente escolhe pelo celular e o fotógrafo recebe a lista pronta.
- **Venda de fotos extras:** carrinho na própria galeria, com Pix e cartão.
- **Reconhecimento facial:** em eventos e formaturas, cada pessoa encontra as próprias fotos com uma selfie.
- **Contratos:** modelos prontos e assinatura digital.
- **Agenda, portfólio e site:** o cliente conhece o trabalho e reserva a data.

## Telas

| Galeria e seleção | Vendas e reconhecimento facial | Álbuns e contratos |
|---|---|---|
| ![Galeria e seleção de fotos pelo celular](telas/galeria-e-selecao.jpg) | ![Venda de fotos extras e busca por reconhecimento facial](telas/vendas-e-reconhecimento-facial.jpg) | ![Álbuns e contratos no painel](telas/albuns-e-contratos.jpg) |

Telas com álbuns e nomes de demonstração.

## Como é feito

```mermaid
flowchart LR
    W[Web<br/>React + TypeScript] --> A[API<br/>FastAPI]
    A --> P[(PostgreSQL)]
    A --> Q[Filas<br/>Celery + Redis]
    Q --> F[Processamento de<br/>fotos e vídeos]
    Q --> V[Reconhecimento facial<br/>InsightFace + Qdrant]
    F --> R[(Cloudflare R2)]
```

- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend:** Python, FastAPI, Celery
- **Dados:** PostgreSQL, Redis, Qdrant
- **Infraestrutura:** Docker, Nginx, Cloudflare

## Contato

Criado por [Leandro Laurenzette](https://www.linkedin.com/in/leandro-laurenzette-3b03a2167), Laurenzette Tecnologia.
