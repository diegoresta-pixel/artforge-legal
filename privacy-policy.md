# Política de Privacidade — ArtForge

**Desenvolvedor:** Diego Resta  
**Contato:** diego.resta@mmstech.com.br  
**Última atualização:** abril de 2026

---

## 1. Introdução

Esta Política de Privacidade descreve como o aplicativo **ArtForge** ("o App"), desenvolvido por Diego Resta, coleta, usa, armazena e protege as informações dos usuários quando instalado em um site Atlassian Jira.

O ArtForge é um orquestrador de geração de artefatos técnicos construído na plataforma Atlassian Forge. Ao instalar e usar o App, você concorda com os termos desta política.

---

## 2. Quais dados o App acessa

O ArtForge acessa os seguintes dados durante sua operação:

**Dados do Jira:**
- Conteúdo de issues (resumo, campos customizados configurados pelo administrador)
- Campos de Assets (identificadores de Produto e Módulo vinculados à issue)
- Identidade do usuário autenticado (para executar ações em nome do usuário)

**Dados de configuração:**
- Configurações inseridas pelo administrador: URL do Confluence, credenciais de acesso ao repositório de código (token de API), mapeamento de produtos e campos customizados
- Essas configurações são armazenadas no KV Storage da plataforma Atlassian Forge, isolado por tenant

**Dados do Confluence:**
- Conteúdo de páginas de documentação técnica acessadas durante a geração de artefatos (leitura apenas)

**Dados do repositório de código:**
- Conteúdo de arquivos de código-fonte acessados durante a geração de artefatos (leitura apenas, via API do provedor configurado: Bitbucket, GitHub ou GitLab)

---

## 3. Como os dados são usados

Os dados acessados pelo ArtForge são usados exclusivamente para:

- Gerar artefatos técnicos (Blueprints, código, casos de teste) com base no conteúdo da issue
- Salvar os artefatos gerados nos campos customizados da issue no Jira
- Buscar documentação técnica relevante no Confluence para enriquecer os artefatos
- Ler o código-fonte do repositório configurado para garantir que o código gerado siga os padrões reais do projeto

**O App não usa os dados para nenhuma finalidade além das descritas acima.**

---

## 4. Armazenamento e retenção de dados

O ArtForge utiliza o **Atlassian Forge KV Storage** para armazenar:

- Configurações do tenant (campos customizados, credenciais do repositório, URL do Confluence)
- Conteúdo dos papéis do agente (prompts e templates — não contêm dados pessoais)

Os dados são armazenados na infraestrutura da Atlassian, isolados por tenant (site Jira). O ArtForge **não mantém servidores próprios** nem copia dados para sistemas externos.

As credenciais de acesso ao repositório (token de API) são armazenadas no KV Storage da Atlassian e transmitidas diretamente para a API do provedor configurado (Bitbucket, GitHub ou GitLab) durante a execução. **Essas credenciais nunca são enviadas para servidores do desenvolvedor.**

---

## 5. Compartilhamento de dados com terceiros

O ArtForge realiza chamadas às seguintes APIs externas, exclusivamente para leitura de arquivos de código-fonte:

| Serviço | URL | Finalidade |
|---|---|---|
| Bitbucket Cloud | api.bitbucket.org | Leitura de repositórios (quando configurado) |
| GitHub | api.github.com | Leitura de repositórios (quando configurado) |
| GitLab | gitlab.com | Leitura de repositórios (quando configurado) |

Apenas o provedor configurado pelo administrador é acessado. Nenhum dado é enviado para outros terceiros.

---

## 6. Segurança

O ArtForge é construído na plataforma **Atlassian Forge**, que fornece isolamento de dados por tenant, execução segura de código e conformidade com os padrões de segurança da Atlassian. Para mais informações sobre a segurança da plataforma Forge, consulte a [documentação de segurança da Atlassian](https://developer.atlassian.com/platform/forge/security/).

O desenvolvedor recomenda que o administrador utilize tokens de API com o menor escopo necessário (somente leitura) ao configurar o acesso ao repositório.

---

## 7. Direitos do usuário (LGPD)

Em conformidade com a **Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018)**, os usuários têm direito a:

- **Acesso:** Solicitar informações sobre quais dados pessoais são processados pelo App
- **Correção:** Solicitar a correção de dados incorretos
- **Exclusão:** Solicitar a exclusão dos dados de configuração armazenados (realizada via desinstalação do App, o que remove os dados do KV Storage)
- **Informação:** Ser informado sobre com quem os dados são compartilhados

Para exercer esses direitos, entre em contato pelo e-mail: **diego.resta@mmstech.com.br**

---

## 8. Dados de menores

O ArtForge é destinado exclusivamente ao uso profissional em ambientes corporativos. Não coletamos intencionalmente dados de menores de 18 anos.

---

## 9. Alterações nesta política

Esta política pode ser atualizada periodicamente. A data da última atualização é indicada no topo deste documento. O uso continuado do App após alterações constitui aceitação da política revisada.

---

## 10. Contato

Para dúvidas, solicitações ou reclamações relacionadas a esta Política de Privacidade:

**Diego Resta**  
E-mail: diego.resta@mmstech.com.br
