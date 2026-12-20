# Portfólio Paulo Aires — adaptação Google Sites / Fase 01

Cópia pública estática baseada na versão 51 do portfólio, consultada em 20/12/2026.
Inclui 31 projetos, 6 categorias, identidade visual, foto pública, capas, filtros, tema e manuais públicos disponíveis no repositório de origem. O conteúdo público foi obtido do endpoint atual, não reconstruído por aproximação.

## Teste local
Extraia o ZIP. Dentro da pasta, execute `python -m http.server 8000` e acesse http://localhost:8000. Também é possível abrir index.html diretamente, mas o servidor local é recomendado.

## Plano de publicação
1. Crie um novo repositório GitHub (por exemplo, portfolio-google-sites). Faça upload dos arquivos desta pasta, inclusive .nojekyll.
2. Em Settings > Pages, selecione Deploy from a branch, main, /(root). Aguarde o endereço confirmado do Pages.
3. No Google Sites, crie um novo site, use Páginas > Adicionar > Incorporação de página inteira, informe o URL confirmado, nomeie Portfólio e verifique no modo de prévia. Publique com o nome desejado se disponível.
4. Verifique links, layout móvel, menus e tema. Se a incorporação de algum aplicativo não funcionar, abra-o em uma nova aba pelo link direto.

## Limitações e administração
- Este pacote é uma versão pública estática. Não altera o original nem seu banco.
- Os botões dos projetos ainda abrem as demonstrações originais; os respectivos servidores, bancos de dados, integrações e jogos não foram migrados. Alguns documentos e as imagens estão incluídos localmente.
- O link Painel administrativo abre o painel protegido do site original. Nenhuma credencial, banco privado, token ou servidor administrativo foi incluído neste ZIP. As edições no painel original não atualizam automaticamente este snapshot.
- A próxima fase deverá definir sincronização/exportação de conteúdo ou administração independente com autenticação real e armazenamento, antes de retirar qualquer dependência da hospedagem original.
- Não há publicação realizada nesta etapa. Endereços do GitHub Pages e Google Sites serão confirmados somente após implantação.
- Fonte: site público original, versão 51, commit 060c1b64c68b32c1c677540ea1a5bb61e1e552dc.

## Validação da Fase 01
- JavaScript: sintaxe validada com Node.js.
- Renderização lógica: 31 cards, seis filtros com contagens corretas, Mata Mutuca como primeiro projeto.
- Recursos locais referenciados pelos cards: verificados.
- Teste visual em navegador e publicação: pendentes.

## Implantação GitHub Pages
Os assets da página foram organizados em uma pasta plana para upload via interface web mantendo um mapa de caminhos. As demonstrações externas conservam seus URLs originais.
