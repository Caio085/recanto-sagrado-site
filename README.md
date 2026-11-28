# Site institucional — Recanto do Sagrado Coração de Jesus

Projeto de extensão curricular (20 h) — Construção de Páginas para Internet, Universidade Christus, 2026.2.
Professor responsável: Pedro Bandeira Milfont. Atividade sem nota (registro de horas de extensão).

**Integrantes e matrículas:** _preencher_

## Como executar
Não há instalação nem servidor. Descompacte o ZIP e abra `index.html` no navegador (clique duplo). A página `links.html` abre pelo botão "Links rápidos" do menu ou diretamente.

## Estrutura
```
index.html        Página principal (landing page institucional)
links.html        Página agregadora de links (foco em celular)
css/style.css     Folha de estilos única
images/           Fotos usadas (versões reduzidas)
screenshots/      Capturas em 360, 768 e 1280 px (index e links)
README.md
```

## Descrição
- **index.html:** cabeçalho fixo com navegação por âncoras, imagem de destaque e seções: Quem somos (história, administração, público atendido), Atividades, Nosso Lar, Eventos, Como ajudar, Voluntariado e Contato, além de rodapé minimalista.
- **links.html:** 7 atalhos (Conheça o Recanto, Como ajudar, Seja voluntário, Nosso Lar, WhatsApp, Instagram, Como chegar) e botão "Voltar ao site principal".
- **Tecnologia:** somente HTML5 semântico e CSS3. Sem JavaScript, frameworks ou bibliotecas. Sem fontes ou recursos externos (fontes do sistema).
- **Acessibilidade:** `lang="pt-BR"`, link "pular para o conteúdo", hierarquia de títulos, landmarks (`header`, `nav`, `main`, `section`, `footer`), texto alternativo nas imagens, foco visível, alvos de toque ≥ 40 px, contraste verificado e respeito a `prefers-reduced-motion`.
- **Responsividade:** testada em 360, 768 e 1280 px, sem rolagem horizontal da página. No celular o menu fixo rola horizontalmente (sem JS).

## Fontes das informações
Todo o texto institucional (história, administração, público, contatos, doações, voluntariado, eventos e Nosso Lar) vem do PDF *DADOS GERAIS — PROJETO DE EXTENSÃO CURRICULAR*. Requisitos e limites seguem o PDF *Extensao_Web_Alunos_20h*. Estrutura HTML segue a *Aula 3 — Introdução ao HTML*.

## Pontos que precisam de confirmação antes de publicar
1. **Fotos:** vieram de capturas de tela do Instagram enviadas pelo grupo e mostram moradoras e irmãs. Confirmar autorização de uso de imagem com a instituição e o professor; trocar ou remover as que não forem autorizadas (`images/`). Nenhum nome de residente foi publicado.
2. **Instagram:** o PDF informa `@rsagradocoracao`; o endereço `instagram.com/rsagradocoracao` foi montado a partir dele.
3. **WhatsApp e mapa:** os links `wa.me` e Google Maps foram montados a partir do número e do endereço confirmados no PDF.
4. **Dados bancários e Pix:** exibidos apenas como texto, como constam no PDF. Não há formulário, botão de pagamento nem simulação de arrecadação. Confirmar com a instituição.
5. **"Botão para cadastro" (Nosso Lar):** o PDF menciona um botão de cadastro, mas não informa destino e o projeto proíbe formulários com dados pessoais. Foi usado um botão para ligar à instituição.
6. A seção de Atividades usa apenas o que o PDF confirma; se a instituição passar mais serviços, incluir.

## Melhorias em relação à versão de 2026.1
Não tive acesso à versão anterior; complete esta seção com a comparação real. Itens implementados nesta versão: página de links independente, menu fixo com navegação por âncoras, linha do tempo da história, seção Nosso Lar com critérios de acolhimento, acessibilidade (skip link, foco, contraste), CSS sem dependências e conteúdo 100% fundamentado no PDF institucional.

## Checklist de testes
- [x] `index.html` e `links.html` abrem sem erros; todos os arquivos referenciados existem
- [x] Âncoras do menu apontam para ids existentes
- [x] Sem rolagem horizontal em 360, 768 e 1280 px
- [x] Sem JavaScript, formulários ou meios de pagamento simulados
- [ ] Testar links externos (WhatsApp, Instagram, Maps) com internet
- [ ] Navegação por teclado (Tab) revisada no navegador do grupo

## Registro individual de horas (modelo)
| Data | Atividade | Evidência | Contribuição | Horas |
|------|-----------|-----------|--------------|-------|
|      |           |           |              |       |
