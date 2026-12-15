# Checklists de Manutenção Preventiva

Aplicativo web com **login e senha** para preencher checklists de manutenção preventiva de equipamentos de laboratórios e oficinas. Roda inteiramente no **Google Apps Script**, usando uma **Planilha Google** como banco de dados — não exige servidor nem instalação.

## Funcionalidades

- Login com senha protegida (hash + salt), sessão de 6 h e bloqueio após 5 tentativas erradas
- Perfis: **Administrador**, **Docente** e **Inspetor**
- Checklist por equipamento: Conforme / Não conforme / N/A, observações, resultado final e assinatura eletrônica
- Rascunhos que podem ser salvos e retomados
- **Cadastros:** criação e edição de equipamentos, itens de checklist e áreas
- **Periodicidade:** cálculo automático da próxima aplicação, com painel de atrasados e vencimentos
- Histórico com filtros, impressão/PDF e exportação CSV
- Inspeções antigas preservam o checklist como era na época (snapshot)

## Perfis

| | Inspetor | Docente | Administrador |
|---|:-:|:-:|:-:|
| Preencher e finalizar checklists | ✅ | ✅ | ✅ |
| Ver histórico | só os seus | todos (leitura) | todos |
| Cadastros (equipamentos, checklists, áreas) | ❌ | ✅ | ✅ |
| Editar/excluir inspeção de outro usuário | ❌ | ❌ | ✅ |
| Gerenciar usuários | ❌ | ❌ | ✅ |

## Instalação (≈ 10 minutos)

1. Crie uma planilha em [sheets.google.com](https://sheets.google.com).
2. Na planilha, abra **Extensões → Apps Script**.
3. Crie os arquivos do projeto copiando o conteúdo de `src/`:
   - `Code.gs` (script)
   - `Seed.gs` (script)
   - `index` (arquivo **HTML**, nomeado exatamente `index`, com o conteúdo de `index.html`)
4. Execute a função **`configurar`** uma única vez e autorize o acesso.
5. **Implantar → Nova implantação → App da Web** — *Executar como: Eu* · *Acesso: Qualquer pessoa* (o app tem login próprio).
6. Abra o link `/exec`. Primeiro acesso: `admin` / `admin123` — a troca de senha é obrigatória.

Guia detalhado em [`docs/LEIA-ME.txt`](docs/LEIA-ME.txt).

### Atualizando uma versão antiga

Cole os novos arquivos, salve e publique uma **Nova versão** da implantação. Não é preciso rodar `configurar` de novo: o sistema atualiza a planilha sozinho, sem perder dados.

## Versão alternativa: Node.js (`node-app/`)

Versão autônoma para rodar em um computador/servidor próprio (Express + SQLite), com login, perfis administrador e inspetor, checklists, histórico e exportação CSV. **Está uma versão atrás** da versão Google: ainda não tem o perfil Docente, o menu Cadastros nem o controle de periodicidade. Instruções em [`node-app/README.md`](node-app/README.md) (`npm install` e `npm start`).

## Estrutura

```
src/                 # versão Google Apps Script (principal)
  Code.gs            # servidor: autenticação, regras e acesso à planilha
  Seed.gs            # equipamentos e itens iniciais
  index.html         # interface (HTML/CSS/JS, sem dependências)
node-app/            # versão Node.js + SQLite (alternativa)
docs/
  LEIA-ME.txt        # guia detalhado da versão Google
  dados/             # planilha original (Engeman) que originou os checklists
```

## Segurança e boas práticas

- Troque a senha padrão do `admin` no primeiro acesso.
- Não edite manualmente as abas da planilha (principalmente `Usuarios`) e compartilhe-a apenas com quem administra o sistema.
- `Seed.gs` contém a lista de equipamentos da instituição; se o repositório for público, revise esse conteúdo antes de publicar.
- Backup: *Arquivo → Fazer uma cópia* da planilha.
