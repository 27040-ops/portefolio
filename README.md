# Portefólio Multimédia & Experiências AR — Nuno Rainho

CTeSP Design Multimédia e Audiovisuais · ESTG — Politécnico de Portalegre · 2026/27

## Estrutura do projeto
- `index.html`, `sobre.html`, `projetos/` — portefólio principal
- `ar-impresso/index.html` + `alvo/alvo.png` + `alvo/alvo.mind` — Experiência A (webcam + impresso)
- `ar-ecra/index.html` + `alvo/alvo-ecra.png` + `alvo/alvo-ecra.mind` — Experiência B (telemóvel + ecrã)
- `media/` — `demo-ar-impresso.mp4` e `demo-ar-ecra.mp4`
- `lib/` — bibliotecas locais (quando aplicável)

## Resposta à pergunta de cada experiência
- **Experiência A (AR Impresso):** O que ganha por estar ancorado no papel é a tangibilidade: o utilizador segura, roda e afasta o impresso físico à frente da webcam, tornando a descoberta espacial impossível num vídeo linear.
- **Experiência B (AR Ecrã):** O que ganha por estar ancorado no portefólio no ecrã é a segunda camada de leitura: a montra mantém-se limpa e o telemóvel revela processo/making-of sem duplicar páginas.

## Decisões técnicas
- **A-Frame 1.5.0 + MindAR 1.2.5** com `autoStart: false` e arranque explícito após o clique no ecrã de entrada (evita pedidos duplicados a `getUserMedia` e respeita o bloqueio de `file://`).
- Estados explícitos de rastreamento (*à procura*, *encontrado*, *perdido*), mensagem de erro de câmara e fallback sem câmara em ambas as páginas.
- Vídeos de demonstração (20–50 s) em `media/` como recurso de segurança se a câmara falhar.

## Medições de desempenho
- **Tempo até ao 1.º fotograma:** Não medido formalmente antes da entrega (sujeito a verificação na apresentação).
- **FPS médio:** Não medido formalmente antes da entrega (sujeito a verificação na apresentação).
- **Peso das páginas / media:** HTML/CSS leve; vídeos de demonstração comprimidos para respeitar o limite de upload direto no GitHub (25 MB).

## Testes realizados
- **Computador:** Testado em navegador local via servidor HTTP (Live Server / localhost), com validação da câmara e rastreamento na Experiência A.
- **Telemóveis:** Experiência B preparada para acesso em HTTPS; registo de limitação em ambiente sem HTTPS durante os testes rápidos.

## Créditos
- Bibliotecas: A-Frame e MindAR.
- Media e alvos: autoria própria (Nuno Rainho).
