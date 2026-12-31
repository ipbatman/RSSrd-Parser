# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · **Português** · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Ícone do RSSrd Parser Studio](../icons/icon-128.png)

**Editor visual de modelos de extração de artigos para [RSSrd](https://github.com/ipbatman/RSSrd).**

O Parser Studio ajuda a configurar o processamento de páginas web de recursos específicos sem examinar manualmente o HTML. O utilizador seleciona o contentor do artigo, marca os blocos indesejados, verifica o resultado e exporta as regras para JSON. O RSSrd utiliza este modelo ao carregar o texto integral dos artigos do sítio correspondente.

A extensão funciona no Google Chrome e no Microsoft Edge com base no Manifest V3. Não necessita de um servidor separado.

## Funcionalidades

- Seleção visual do corpo do artigo e dos elementos a excluir.
- Navegação entre elementos HTML pai e filho.
- Geração automática de seletores CSS tendo em conta o contexto dos elementos pai.
- Edição manual de seletores.
- Diagnóstico do número de correspondências e pré-visualização do conteúdo dos contentores encontrados.
- Refinamento de seletores demasiado abrangentes.
- Deteção de conflitos entre contentores selecionados e elementos antepassados excluídos.
- Pré-visualização do texto com base no DOM atual e, separadamente, no HTML de origem.
- Armazenamento local de rascunhos para cada domínio.
- Importação e exportação de modelos no formato JSON v1.

## Instalação

**Versão atual: 0.2.0.**

1. Descompacte o arquivo `RSSrd-Parser-Studio-v0.2.0.zip` numa pasta separada. O arquivo contém apenas a extensão do navegador, sem a aplicação Android RSSrd.
2. Abra a página de gestão de extensões:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Ative o **Modo de programador**.
4. Clique em **Carregar descompactada**.
5. Selecione a pasta `parser-studio` que contém o ficheiro `manifest.json`.
6. Se necessário, fixe o ícone do RSSrd Parser Studio na barra do navegador.

Para atualizar, substitua os ficheiros da extensão instalada pela nova versão, clique no botão de recarregar a extensão e atualize a página web aberta.

Ainda não existe uma publicação na loja oficial de extensões.

## Criação de um modelo

### 1. Abra um artigo

Aceda à página da publicação do recurso pretendido e clique no ícone do Parser Studio. O editor aparecerá sobre a página aberta. Clicar novamente no ícone ou no botão de fechar desativa o editor.

### 2. Configure o âmbito de aplicação

Indique o nome do modelo, os domínios e o padrão do caminho do URL.

| Campo | Exemplo | Finalidade |
| --- | --- | --- |
| Nome | Smart-Lab | Nome do modelo |
| Domínios | `smart-lab.ru` | Nomes de anfitrião exatos |
| Padrão de endereço | `/blog/news/*` | Secção do sítio à qual se aplica a regra |

O padrão `/*` abrange todos os caminhos do sítio. Se o recurso utilizar esquemas diferentes para notícias e críticas, crie ficheiros de modelo separados para essas secções.

### 3. Selecione o corpo do artigo

1. Clique em **+ Corpo do artigo**.
2. Passe o cursor sobre o texto principal e clique no elemento pretendido.
3. Se necessário, utilize os botões **↑ Pai** e **↓ Filho** para refinar os limites do bloco.
4. Clique em **Adicionar**.

A extensão gerará um seletor CSS e inseri-lo-á no campo «Corpo do artigo». Pode selecionar vários contentores; as correspondências aninhadas não devem duplicar o texto.

### 4. Exclua os blocos indesejados

Clique em **− Exclusão**, selecione um bloco publicitário, recomendações, um formulário de início de sessão ou outro elemento indesejado e clique em **Adicionar**.

Repita a ação para os restantes blocos. Também pode introduzir seletores CSS manualmente, um por linha.

| Seletor | O que seleciona |
| --- | --- |
| `.advertisement` | Elementos com a classe advertisement |
| `#login-form` | Elemento com o identificador login-form |
| `form[action="/login/"]` | Formulários com o atributo action especificado |
| `div.topic > div.content` | Contentor content diretamente dentro de topic |

As exclusões aplicam-se dentro do conteúdo selecionado. Se o elemento excluído for um antepassado do contentor selecionado, o editor sugerirá refinar a seleção para garantir a compatibilidade com o RSSrd.

### 5. Verifique os seletores

Na secção **Verificação de seletores**, o editor mostra:

- o número de correspondências de cada seletor;
- os contentores encontrados e excertos do seu texto;
- os contentores incluídos e excluídos;
- as exclusões que se sobrepõem ao corpo do artigo;
- os conflitos de compatibilidade.

Se um seletor encontrar vários blocos, utilize o botão **Manter apenas este bloco** junto do contentor pretendido. O editor tentará encontrar um seletor mais preciso.

Em caso de conflito por exclusão de um antepassado, refine o seletor do corpo do artigo ou clique em **Excluir diretamente o contentor**. A exportação é bloqueada enquanto o conflito não for resolvido.

### 6. Verifique o resultado

Clique em **Pré-visualização** para ver o texto extraído do DOM atual da página.

Em seguida, clique em **HTML de origem**. A extensão tentará recarregar a página sem transmitir credenciais e verificar os seletores no HTML obtido sem executar JavaScript.

Isto é especialmente importante para sítios com esquemas dinâmicos: alguns elementos existem no navegador, mas estão ausentes do HTML recebido pelo RSSrd.

Verifique o modelo em várias publicações do recurso. O rascunho é guardado localmente para o domínio atual.

### 7. Exporte JSON

Clique em **Exportar JSON**. O navegador descarregará um ficheiro como `smart-lab.ru.rssrd.json`.

O editor bloqueia a exportação se detetar um conflito por exclusão de um antepassado, um resultado vazio na página atual ou a ausência de texto no HTML de origem já verificado. Caso existam vários contentores resultantes, a extensão solicitará a confirmação da exportação.

Para alterar um modelo criado anteriormente, clique em **Importar JSON** e selecione um ficheiro com uma regra no formato v1.

## Aplicação do modelo no RSSrd

Numa versão do RSSrd que suporte modelos personalizados:

1. Transfira o ficheiro JSON para o dispositivo Android.
2. Abra **Definições → Modelos de análise**.
3. Selecione **Importar JSON**.
4. Indique o ficheiro e recarregue o texto integral do artigo, se esta função estiver disponível na sua versão da aplicação.

O RSSrd compara o domínio e o caminho do artigo com as regras dos modelos, extrai os contentores selecionados e remove os elementos excluídos. Se não existir uma regra adequada ou um resultado utilizável, a aplicação pode utilizar o analisador automático integrado.

> O Parser Studio não substitui o RSSrd nem modifica os próprios feeds RSS. Para utilizar JSON, é necessária uma versão do RSSrd que suporte o formato de modelos v1. A disponibilidade das funcionalidades de nova análise, cópia de segurança e gestão de modelos depende da versão da aplicação Android.

## Formato JSON v1

Exemplo de modelo para Smart-Lab:

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Campo | Tipo | Finalidade |
| --- | --- | --- |
| `version` | Número | Versão do formato, atualmente 1 |
| `name` | Cadeia de caracteres | Nome do modelo |
| `hosts` | Array de cadeias | Nomes de anfitrião permitidos |
| `rules` | Array de objetos | Regras para as secções do sítio |
| `rules[].path` | Cadeia de caracteres | Padrão do caminho do URL |
| `rules[].body` | Array de cadeias | Seletores CSS de conteúdo |
| `rules[].exclude` | Array de cadeias | Seletores CSS de exclusão, pode estar vazio |

Os domínios devem corresponder exatamente. O carácter `*` no padrão de caminho corresponde a qualquer sequência de caracteres. Os parâmetros de consulta e o fragmento do URL não fazem parte do padrão.

No editor atual é possível importar e exportar uma regra de cada vez. O JSON v1 permite várias regras, mas o editor não sobrescreve um ficheiro com várias regras: rejeita essa importação sem perda de dados.

Exemplos:

- [Exemplo geral](example.rssrd.json)
- [Modelo Smart-Lab](smart-lab.example.rssrd.json)

## Resolução de problemas comuns

### Um formulário de início de sessão aparece no artigo

No Smart-Lab, o seletor genérico `div.content` corresponde tanto ao corpo do artigo como ao bloco de início de sessão.

Utilize um seletor mais preciso:

```css
div.topic > div.content
```

Na secção de diagnóstico pode ver as duas correspondências e manter o contentor pretendido. A exclusão adicional `#login-form` só é útil quando o bloco correspondente se sobrepõe efetivamente ao corpo do artigo selecionado.

### O texto está presente no navegador, mas o RSSrd não o recebe

Verifique o HTML de origem. Se a publicação for carregada através de JavaScript ou exigir autenticação, a estrutura do HTML disponível para o RSSrd poderá diferir do DOM do navegador. O modelo não executa JavaScript nem dá acesso a conteúdos restritos.

## Verificação no VirusTotal

Em 31 de dezembro de 2026, nenhum dos 65 motores de análise assinalou o ficheiro como malicioso (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60 407 bytes
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`