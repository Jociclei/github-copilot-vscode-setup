# 🤖 Configurando o GitHub Copilot no VS Code
> Projeto desenvolvido como parte do desafio prático da DIO — Microsoft Application Platform

---

## 📋 Descrição do Projeto

Guia completo de **preparação do ambiente de desenvolvimento** com **GitHub Copilot** integrado ao **Visual Studio Code**, explorando como a IA assistiva acelera a produtividade, reduz erros e auxilia desde autocomplete inteligente até geração de testes e documentação automática.

---

## 🛠️ Pré-requisitos

| Requisito | Versão Mínima |
|---|---|
| Visual Studio Code | 1.85+ |
| GitHub Copilot (assinatura) | Individual / Business / Enterprise |
| Node.js (para projetos JS/TS) | 18 LTS+ |
| Python | 3.10+ |
| Git | 2.40+ |

---

## 🚀 Passo a Passo — Configuração do Ambiente

### 1. Instalar o VS Code
Baixe em [code.visualstudio.com](https://code.visualstudio.com) e instale para seu sistema operacional.

### 2. Instalar as Extensões do GitHub Copilot

Abra o VS Code, acesse o painel de extensões (`Ctrl+Shift+X`) e instale:

```
GitHub Copilot          → ID: GitHub.copilot
GitHub Copilot Chat     → ID: GitHub.copilot-chat
```

Ou via terminal:
```bash
code --install-extension GitHub.copilot
code --install-extension GitHub.copilot-chat
```

### 3. Autenticar com sua Conta GitHub

1. Após instalar, clique no ícone de conta no canto inferior esquerdo do VS Code
2. Selecione **"Sign in with GitHub to use GitHub Copilot"**
3. O navegador abrirá — autorize o acesso
4. Retorne ao VS Code — o ícone do Copilot aparecerá na barra de status ✅

### 4. Verificar Ativação

No canto inferior direito do VS Code, você verá o ícone do Copilot:
- ✅ **Ativo** → ícone branco/colorido
- ❌ **Inativo** → ícone com X (verifique assinatura em github.com/settings/copilot)

---

## ⚙️ Configurações Recomendadas (`settings.json`)

```json
{
  // GitHub Copilot — configurações principais
  "github.copilot.enable": {
    "*": true,
    "plaintext": false,
    "markdown": true,
    "yaml": true,
    "python": true,
    "javascript": true,
    "typescript": true
  },

  // Copilot Chat
  "github.copilot.chat.localeOverride": "pt-BR",

  // Sugestões inline
  "editor.inlineSuggest.enabled": true,
  "editor.inlineSuggest.showToolbar": "onHover",

  // Aceitar sugestão com Tab
  "editor.tabCompletion": "on",

  // Mostrar sugestões automaticamente
  "editor.quickSuggestions": {
    "other": "on",
    "comments": "off",
    "strings": "on"
  }
}
```

---

## ⌨️ Atalhos de Teclado Essenciais

| Ação | Windows/Linux | Mac |
|---|---|---|
| Aceitar sugestão completa | `Tab` | `Tab` |
| Recusar sugestão | `Esc` | `Esc` |
| Próxima sugestão | `Alt + ]` | `Option + ]` |
| Sugestão anterior | `Alt + [` | `Option + [` |
| Abrir painel Copilot | `Alt + \` | `Option + \` |
| Abrir Copilot Chat | `Ctrl + Shift + I` | `Cmd + Shift + I` |
| Inline Chat | `Ctrl + I` | `Cmd + I` |

---

## 💡 Funcionalidades em Prática

### 1. Autocomplete Inteligente
O Copilot sugere código baseado no contexto. Basta começar a digitar:

```python
# Apenas digitando o comentário, o Copilot sugere a função completa:
# Função para validar CPF brasileiro

def validar_cpf(cpf: str) -> bool:
    # Copilot gera todo o algoritmo de validação com módulo 11
    cpf = ''.join(filter(str.isdigit, cpf))
    if len(cpf) != 11 or cpf == cpf[0] * 11:
        return False
    for i in range(9, 11):
        soma = sum(int(cpf[j]) * (i + 1 - j) for j in range(i))
        digito = (soma * 10 % 11) % 10
        if int(cpf[i]) != digito:
            return False
    return True
```

### 2. Geração de Testes Automaticamente
Com o arquivo de código aberto, use o Copilot Chat:

```
/tests Gere testes unitários com pytest para a função validar_cpf
```

```python
# Copilot gera automaticamente:
import pytest
from validator import validar_cpf

class TestValidarCPF:
    def test_cpf_valido(self):
        assert validar_cpf("529.982.247-25") == True

    def test_cpf_invalido(self):
        assert validar_cpf("111.111.111-11") == False

    def test_cpf_todos_iguais(self):
        assert validar_cpf("000.000.000-00") == False

    def test_cpf_sem_formatacao(self):
        assert validar_cpf("52998224725") == True

    def test_cpf_vazio(self):
        assert validar_cpf("") == False
```

### 3. Explicar Código Legado
Selecione qualquer trecho de código → clique com botão direito → **"Copilot: Explain"**

```python
# Código misterioso no projeto legado:
r = lambda n: int(''.join(reversed(str(n))))
f = lambda x: x == r(x)

# Copilot Chat explica:
# "r() inverte os dígitos de um número.
#  f() verifica se um número é palíndromo
#  (lê-se igual de frente e de trás). Ex: 121, 1331"
```

### 4. Refatorar com `/fix`
```
/fix Este código tem um bug de SQL Injection, corrija-o
```

```python
# ANTES (vulnerável):
query = f"SELECT * FROM users WHERE email = '{email}'"

# DEPOIS (Copilot sugere):
query = "SELECT * FROM users WHERE email = ?"
cursor.execute(query, (email,))
```

### 5. Gerar Documentação com `/doc`
```
/doc Documente esta função no padrão Google Style
```

```python
def calcular_juros_compostos(principal: float, taxa: float, periodo: int) -> float:
    """
    Calcula o montante final com juros compostos.

    Args:
        principal: Valor inicial do investimento em reais.
        taxa: Taxa de juros por período (ex: 0.05 para 5%).
        periodo: Número de períodos de capitalização.

    Returns:
        Montante final após aplicação dos juros compostos.

    Example:
        >>> calcular_juros_compostos(1000, 0.05, 12)
        1795.86
    """
    return principal * (1 + taxa) ** periodo
```

---

## 🗣️ Melhores Prompts para o Copilot Chat

```bash
# Criar endpoint REST completo
"Crie um endpoint POST /api/pagamentos em FastAPI com validação Pydantic,
tratamento de erros e retorno padronizado"

# Revisar segurança
"Revise este código Python em busca de vulnerabilidades de segurança
e sugira correções seguindo OWASP Top 10"

# Otimizar query SQL
"Esta query SQL está lenta em tabelas com 10 milhões de registros.
Sugira otimizações com índices e reescrita da query"

# Criar Dockerfile
"Crie um Dockerfile multi-stage otimizado para esta aplicação Python/FastAPI
com práticas de segurança (non-root user, minimal image)"

# Gerar dados de teste
"Gere 20 registros de teste realistas em JSON para uma tabela de clientes
com nome, CPF válido, email e endereço brasileiro"
```

---

## 📁 Estrutura do Projeto de Exemplo

```
github-copilot-demo/
├── .vscode/
│   ├── settings.json          ← Configurações do Copilot
│   └── extensions.json        ← Extensões recomendadas
├── src/
│   ├── validators/
│   │   ├── cpf_validator.py   ← Gerado com Copilot
│   │   └── boleto_validator.py
│   └── api/
│       └── routes.py          ← Endpoints gerados com Copilot
├── tests/
│   └── test_validators.py     ← Testes gerados com /tests
├── .github/
│   └── copilot-instructions.md ← Instruções customizadas
└── README.md
```

### Arquivo `.github/copilot-instructions.md`
Instruções customizadas que o Copilot seguirá em todo o projeto:
```markdown
## Instruções para o GitHub Copilot

- Sempre escreva código em português nos comentários e docstrings
- Use tipagem estática (type hints) em todo código Python
- Siga o padrão PEP 8 para Python e ESLint Airbnb para JavaScript
- Sempre inclua tratamento de exceções
- Nunca use secrets ou senhas hardcoded no código
- Prefira funções puras e imutabilidade sempre que possível
- Gere testes para toda função criada
```

---

## 💡 Insights e Aprendizados

### Copilot é um Par Programador, Não um Substituto
O maior aprendizado foi mudar a mentalidade: o Copilot não escreve código por você, ele escreve **com** você. A qualidade das sugestões depende diretamente da qualidade dos comentários e contexto que você fornece. Comentários descritivos geram código muito melhor.

### O Arquivo `copilot-instructions.md` Muda Tudo
Criar instruções customizadas no repositório garante consistência em todo o time. O Copilot passa a seguir os padrões do projeto automaticamente — convenções de nomenclatura, estilo de código, idioma dos comentários. É como onboarding automático para a IA.

### `/fix` para Segurança Vale Ouro
Passar código legado pelo `/fix` com foco em segurança revelou vários SQL Injections e variáveis de ambiente hardcoded que passariam despercebidos em code review manual. O Copilot não substitui um pentest, mas é uma primeira camada de revisão muito eficaz.

### Prompts Específicos = Resultados Melhores
"Crie uma função" gera código genérico. "Crie uma função Python que valide CPF brasileiro usando o algoritmo módulo 11, com type hints, docstring Google Style e que levante ValueError para entradas inválidas" gera exatamente o que você precisa.

---

## 🔮 Possibilidades de Evolução

- **GitHub Copilot Workspace** — planejamento e implementação de features completas diretamente no browser
- **GitHub Copilot for Azure** — extensão específica para gerar código de infraestrutura Azure (Bicep, ARM templates)
- **Copilot Extensions** — criar extensões customizadas do Copilot Chat com conhecimento específico do seu domínio
- **GitHub Actions + Copilot** — usar IA para revisar PRs automaticamente e sugerir melhorias no pipeline CI/CD

---

## 🛠️ Extensões Complementares Recomendadas

```
GitLens                  → Histórico e blame do Git inline
Error Lens               → Erros e warnings inline no código
Prettier                 → Formatação automática de código
Python (Microsoft)       → Suporte completo a Python
REST Client              → Testar APIs direto no VS Code
Thunder Client           → Alternativa ao Postman no VS Code
Azure Tools              → Suite completa de ferramentas Azure
```

---

## 📚 Referências

- [GitHub Copilot Docs](https://docs.github.com/copilot)
- [GitHub Copilot no VS Code](https://code.visualstudio.com/docs/copilot/overview)
- [Copilot Best Practices](https://docs.github.com/copilot/using-github-copilot/best-practices-for-using-github-copilot)
- [Repositório Base DIO](https://github.com/digitalinnovationone/Microsoft_Application_Platform)

---

*⭐ Se este projeto foi útil, deixe uma estrela no repositório!*
