# Password Manager

Um gerenciador de senhas pessoal, **local e sem nuvem**, com app de **desktop (Windows)** e app **Android**. As senhas ficam guardadas **criptografadas** no próprio aparelho; a sincronização entre o computador e o celular acontece **pela rede local (Wi-Fi de casa)**, sem servidores de terceiros.

> Projeto pessoal / educacional. **Não é um produto auditado.** Veja o aviso de segurança abaixo antes de usar com senhas reais.

## Motivação

Construí este projeto como um exercício pessoal: queria um cofre de senhas totalmente sob meu controle, sem depender de nuvem de terceiros. No caminho, percebi o quanto a IA pode acelerar e viabilizar ideias de quem não tem um background técnico profundo — ao mesmo tempo em que reforça a importância do **pensamento crítico** para revisar o que é gerado e da **atenção à segurança** num cenário de ataques cibernéticos cada vez mais frequentes.

## Recursos

- **Cofre criptografado** com AES-256-GCM; a chave do cofre é derivada da sua senha mestra (PBKDF2-SHA256).
- **2FA** no desktop via app autenticador (TOTP, padrão RFC 6238).
- **Desktop (Windows):** cadastro/edição/exclusão de senhas, gerador de senhas (tamanho e complexidade configuráveis), organização por tags, coluna de "revisar até" e destaque de senhas vencidas.
- **Android:** consulta e também criar/editar/excluir, desbloqueio pela credencial do aparelho (PIN/padrão/biometria), filtro por tags e gerador de senhas.
- **Sincronização nos dois sentidos** PC ⇄ celular pela rede local (regra "mais recente vence").
- **Backup exportável** cifrado por senha, tanto no desktop quanto no celular.

## Estrutura

```
desktop/   App do PC (Go + interface web embutida)
android/   App Android (Kotlin + Jetpack Compose)
```

## Como rodar o desktop

Requer [Go](https://go.dev/) 1.24+.

```bash
cd desktop
go run .            # ou: go build -o "Password Manager.exe" .
```

No Windows, para gerar o executável com janela própria (sem console):

```bash
go build -ldflags "-H windowsgui -s -w" -o "Password Manager.exe" .
```

**Credenciais de fábrica (TROQUE no primeiro acesso):**

```
login: admin@exemplo.com
senha: mude-esta-senha
```

Troque a senha logo no início (há o fluxo "Esqueci a senha" com o autenticador). Os dados do cofre são criados em `%AppData%\PasswordManager\` e **nunca** devem ser versionados.

## Como compilar o Android

Abra a pasta `android/` no Android Studio e rode (▶). O `applicationId`/`namespace` é `com.example.passwordmanager` — troque por um identificador seu antes de distribuir. Para parear com o PC, use a opção de sincronização no app do desktop (QR code), com os dois na mesma rede.

## ⚠️ Aviso de segurança

Este é um projeto feito para estudo e uso pessoal, **não passou por auditoria de segurança** independente. "Fazer o seu próprio gerenciador de senhas" tem riscos: para dados realmente críticos, ferramentas consagradas e auditadas (Bitwarden, KeePass, 1Password) continuam sendo a recomendação. Use este projeto por sua conta e risco.

Boas práticas se for usar/estudar:
- Troque as credenciais de fábrica imediatamente.
- **Nunca** faça commit de `vault.json`, `account.json`, `recovery.key`, `sync.json` ou arquivos `.pmbackup` (já estão no `.gitignore`).
- Guarde em local seguro a sua senha mestra e os códigos de recuperação do 2FA.

## Licença

MIT — veja [LICENSE](LICENSE).
