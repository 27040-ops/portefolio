# Portefólio Web com Realidade Aumentada — Nuno Rainho

Projeto desenvolvido no âmbito do **CTeSP em Design Multimédia e Audiovisuais** (ESTG — Instituto Politécnico de Portalegre, ano letivo 2026/27).

* **Autor:** Nuno Rainho
* **Email:** 27040@uportalegre.pt
* **Link publicado (HTTPS):** [Colocar aqui o link do GitHub Pages quando publicares]

---

## 1. Estrutura do Projeto

* `index.html` — Página inicial do portefólio
* `sobre.html` — Apresentação pessoal e contactos
* `estilo.css` — Folha de estilos global
* `README.md` — Documentação, decisões, testes e créditos
* `projetos/projeto-1.html` — Ficha detalhada do Projeto 1
* `projetos/projeto-2.html` — Ficha detalhada do Projeto 2
* `ar-impresso/index.html` — Experiência A (Webcam + Objeto Impresso)
* `ar-impresso/alvo/alvo.png` e `alvo.mind` — Imagem e ficheiro compilado do alvo impresso
* `ar-ecra/index.html` — Experiência B (Telemóvel + Ecrã)
* `ar-ecra/alvo/alvo-ecra.png` e `alvo-ecra.mind` — Imagem e ficheiro compilado do alvo no ecrã
* `media/demo-ar-impresso.mp4` — Vídeo de demonstração da Experiência A (20–50 s)
* `media/demo-ar-ecra.mp4` — Vídeo de demonstração da Experiência B (20–50 s)

---

## 2. Conceito e Resposta às Perguntas das Experiências

### Experiência A — AR Impresso (Webcam + Suporte Físico)
* **O que ganha por estar ancorada num objeto impresso?**
  Ao ancorar a camada digital num suporte físico impresso (cartão, postal ou cartaz em papel mate), o objeto deixa de ser estático e ganha uma extensão interativa no espaço real. O utilizador manipula o objeto físico com as mãos enquanto vê elementos 3D e informação complementar reagirem em tempo real à orientação e distância em frente à webcam.
* **Decisões de desenho do alvo e da cena:**
  [Explica aqui como desenhaste o alvo.png — contraste elevado, formas assimétricas, ausência de padrões repetitivos — e o que colocaste na cena 3D.]

### Experiência B — AR Ecrã (Telemóvel + Portefólio no Ecrã)
* **O que ganha por estar ancorada no próprio portefólio no ecrã?**
  O ecrã do computador mantém-se como uma montra limpa, legível e organizada, enquanto o telemóvel funciona como uma "lente" que abre uma segunda camada de leitura no mesmo espaço. Sem sobrecarregar a interface web, o visitante revela bastidores, processo criativo, making of ou modelos 3D diretamente sobre a imagem apresentada no ecrã.
* **Decisões de desenho do alvo e da cena:**
  [Explica aqui como desenhaste o alvo-ecra.png, como lidaste com o brilho/reflexos do monitor e o que revelas na cena AR.]

---

## 3. Registo de Testes e Medições

Preenche a tabela abaixo após testares as duas experiências em condições reais:

| Critério / Condição | Experiência A (AR Impresso) | Experiência B (AR Ecrã) |
| :--- | :--- | :--- |
| **Dispositivo e navegador** | [Ex.: Portátil Windows · Chrome] | [Ex.: Smartphone Android/iOS · Chrome/Safari] |
| **Iluminação testada** | [Ex.: Luz natural indireta / candeeiro lateral sem brilho] | [Ex.: Ecrã a 70% de brilho, sem reflexo direto de janela] |
| **Distância ideal de deteção** | [Ex.: 25 cm a 45 cm da webcam] | [Ex.: 20 cm a 40 cm do ecrã] |
| **Estabilidade do rastreio** | [Ex.: Rápido a encontrar; mantém ancoragem ao rodar até ~45°] | [Ex.: Estável se evitar reflexo; recupera rápido após perder] |
| **Comportamento sem câmara** | Aviso de erro claro + versão alternativa sem câmara visível | Aviso de erro claro + versão alternativa sem câmara visível |

---

## 4. Como Executar Localmente

1. Como os navegadores exigem **HTTPS** (ou `localhost`) para permitir o acesso à câmara, abre a pasta `portefolio/` através de um servidor local (por exemplo, a extensão **Live Server** no Visual Studio Code).
2. Acede a `index.html` e navega até **AR Impresso** ou **AR Ecrã**.
3. Para testar no telemóvel (Experiência B), utiliza o link publicado em **HTTPS** (GitHub Pages).

---

## 5. Créditos e Recursos Utilizados

* **A-Frame (v1.5.0):** Framework web para construção de cenas 3D/WebXR — https://aframe.io/
* **MindAR (v1.2.5):** Biblioteca open-source de Image Tracking para WebAR — https://hiukim.github.io/mind-ar-js-doc/
* **Modelos 3D / Tipografia / Imagens:** [Indica aqui se todos os alvos e modelos foram criados por ti ou lista a autoria/licença de algum modelo 3D externo que venhas a usar]