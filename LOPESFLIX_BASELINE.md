# Lopesflix — base técnica 1.5.9

## Escopo desta etapa

Este projeto usa o ZIP fornecido pelo usuário, cuja versão declarada em `package.json` é **1.5.9**. A etapa inicial é uma preparação de identidade e auditoria, não um redesign. A interface, os fluxos, os recursos e as dependências funcionais foram mantidos.

## Alterações aplicadas

- Nome do pacote npm: `lopesflix-tv-smart`.
- Nome exibido no manifesto webOS: `Lopesflix`.
- Identificador webOS: `com.lopesflix.tv`.
- IDs dos serviços webOS derivados: `com.lopesflix.tv.service` e `com.lopesflix.tv.plugin.service`.
- Referências internas a esses IDs e nomes de artefatos IPK atualizadas para o novo identificador.
- README de entrada atualizado para identificar o fork e apontar a origem/licença.

## O que foi mantido

- UI, CSS, navegação, controle por foco/D-pad, player, catálogos, configurações e recursos presentes na base.
- Arquitetura, módulos e lógica funcional do projeto original.
- Versão do aplicativo: `1.5.9` (não foi incrementada).
- Licença `LICENSE` GNU GPL v3 e arquivos de atribuição existentes.
- Ícones, splash e logos originais permanecem intocados nesta fase; a troca visual de marca fica para uma etapa posterior.

## Compatibilidade webOS 4 — limite importante

O README upstream declara suporte do app, reprodução direta e legendas externas no LG webOS 4. Também declara que o companion service para metadados de faixas embutidas e torrent/P2P não está disponível nesse runtime, pois webOS 4 usa Node 0.12; execução de plugins requer webOS 5. Portanto, não se deve presumir que todas as funções disponíveis em Android, desktop ou TVs mais novas funcionem na LG webOS 4.

## Estrutura principal

- `js/app.js`, `js/app.legacy.js`: entrada e inicialização da aplicação.
- `js/core/`: lógica de domínio, player, rede, autenticação, armazenamento e serviços.
- `js/data/`: repositórios e acesso a dados locais/remotos.
- `js/ui/`: telas, componentes, navegação e apresentação.
- `js/platform/webos/`: integração específica com webOS.
- `services/webos/`: serviço auxiliar e runtime local empacotável.
- `scripts/build.mjs`: gera bundles modernos e legados.
- `scripts/package-webos.mjs`: prepara app/serviços e gera o IPK via `ares-package`.
- `appinfo.json`: manifesto e identidade do aplicativo webOS.

## Compilação

Requisitos declarados pelo projeto: Node.js `^22.22.3 || ^24.15.0 || >=26.0`, npm e ferramentas webOS CLI (`ares-package`).

```bash
npm ci
npm run build
npm run package:webos
```

O pacote padrão é destinado a 1920x1080. Existe também `npm run package:webos:720` para 1280x720. O build deve ser validado no ambiente de desenvolvimento e depois instalado/testado no simulador e na TV real.

## Estado de validação desta entrega

A inspeção do código e a preparação dos metadados foram realizadas. A instalação de dependências não concluiu no ambiente desta sessão; por isso, **não foi possível executar `npm run build`, `npm test` nem gerar/validar um IPK** aqui. Não considerar o ZIP como um IPK pronto. A próxima etapa técnica é executar os comandos acima com a versão de Node exigida e o webOS CLI instalado, corrigindo apenas erros de build/empacotamento sem alterar recursos.

## Licença e atribuição

A base contém a licença GNU GPL v3. Este fork mantém o arquivo `LICENSE` e registra a origem upstream. Ao redistribuir o Lopesflix, preserve os avisos de copyright/licença e cumpra as obrigações da GPL v3, incluindo disponibilizar o código-fonte correspondente aos destinatários nos termos da licença.
