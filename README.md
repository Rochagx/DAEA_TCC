# 🌊 DAEA — Tecnologia contra enchentes

O **DAEA** é um sistema que acelera a evaporação da água acumulada em áreas urbanas para reduzir alagamentos, sem obras caras ou complicadas. A proposta junta hardware (sensores e placa Arduino, com peças impressas em 3D), inteligência artificial e monitoramento em tempo real.

Este repositório é o **site de apresentação do projeto**, desenvolvido como TCC.

**[Acessar o site](https://daea-tcc.vercel.app)**

![Página inicial do DAEA](docs/prints/hero.jpg)

## O que o site apresenta

| Seção | Conteúdo |
| --- | --- |
| Início | O problema das enchentes e a proposta do DAEA, com as tecnologias usadas no projeto |
| Para quem é | Três frentes de uso: cidades inteligentes, comunidades e bairros, e educação/projetos acadêmicos |
| Como funciona | Como o sistema se adapta a centros urbanos e áreas de risco |
| Colaboração | Convite para prefeituras, ONGs, associações e escolas participarem como parceiras |
| Jogo | Link para *The Last Wave*, um jogo sobre os desafios das enchentes |

## Telas

### Para quem é
![Cards de cidades inteligentes, comunidades e educação](docs/prints/solucoes.jpg)

### Como funciona e colaboração
![Seções sobre adaptação do sistema e parcerias](docs/prints/realidade.jpg)

### Celular
<img src="docs/prints/mobile.jpg" alt="Site do DAEA no celular" width="300">

## Tecnologias

**Deste repositório (site):** React 18, TypeScript, Vite, Tailwind CSS, componentes shadcn/ui (Radix), Framer Motion e Lucide, com deploy na Vercel.

**Do projeto DAEA como um todo**, como aparecem no site: Arduino, impressão 3D (Bambu Lab A1), Supabase, OpenAI e Chart.js.

## Como rodar

Pré-requisito: [Node.js](https://nodejs.org/) 18 ou mais novo.

```bash
git clone https://github.com/Rochagx/DAEA_TCC.git
cd DAEA_TCC
npm install
npm run dev
```

Abra o endereço mostrado no terminal.

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve o build localmente |

## Estrutura

```text
src/
├── components/
│   ├── Cabecalho.tsx         # Menu fixo
│   ├── SecaoHero.tsx         # Abertura e tecnologias
│   ├── SecaoBeneficios.tsx   # Para quem é
│   ├── SecaoSolucao.tsx      # A solução
│   ├── SecaoDAEA.tsx         # Como funciona e colaboração
│   ├── SecaoFinal.tsx        # Chamada final e jogo
│   └── ui/                   # Componentes shadcn/ui
└── pages/
    ├── Index.tsx             # Página única
    └── NotFound.tsx
```

## Projetos relacionados

- [DAEA_App2](https://github.com/Rochagx/DAEA_App2): versão simplificada do painel do DAEA ([demo](https://daea-app2.vercel.app))

## Autor

Guilherme Rocha — [GitHub](https://github.com/Rochagx) · [LinkedIn](https://www.linkedin.com/in/guilherme-rocha-tech) · [Portfólio](https://guilhermerochadev-zeta.vercel.app)
