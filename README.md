# Clínica ULBRA: gestão de pacientes (versão do TCC)

Sistema web para a Clínica Escola de Psicologia da ULBRA: formulário de entrada de pacientes, área administrativa protegida e geração dos documentos em PDF.

> Esta é a versão entregue como Trabalho de Conclusão de Curso em 2022. A versão atual está em **[E-A-D-S/clinica-ulbra](https://github.com/E-A-D-S/clinica-ulbra)**.

![Painel com os pacientes cadastrados](docs/telas/painel.webp)

## A história do projeto

**2022, a origem.** O sistema nasceu de uma necessidade real da Clínica Escola de Psicologia: organizar o cadastro e o acompanhamento dos pacientes. Fiz o levantamento com a clínica, defini as regras de atendimento e construí a aplicação, que também foi o meu Trabalho de Conclusão de Curso.

Antes do sistema, o contato e os registros passavam por WhatsApp, e-mail, telefone, Google Forms, planilha e contrato em papel. Desenvolvi a aplicação com um método iterativo e incremental.

**Piloto e validação, 2022.** O sistema rodava no meu computador e ficou acessível pela internet com o ngrok. Em novembro, numa mostra da universidade, deixei um notebook à disposição e um QR code para quem quisesse testar pelo próprio celular. Dez pessoas usaram o sistema e responderam a um questionário sobre facilidade de uso, design e utilidade. Entre elas, três alunas que atuavam na clínica. Todas deram nota 10, e as críticas apontaram dois ajustes, tornar opcional o campo "complemento" e reduzir o texto da tela inicial, que foram atendidos na modernização de 2026. Com a validação e a entrega do TCC, o ciclo foi concluído.

**2026, a modernização.** Retomei o projeto por conta própria para aplicar o que aprendi desde então: atualizei a tecnologia, reforcei a segurança e redesenhei as telas. Hoje ele é uma peça de portfólio, com dados fictícios.

### O texto de origem

Trecho da abertura da tela inicial de 2022, como foi escrito:

> **Bem vindo a Ulbra**
>
> **Sobre nós: SISAM e Clínica Escola:**
>
> A Clínica-escola é um espaço de atendimento psicológico realizado por alunos formandos do Curso de Psicologia, sob a supervisão de professores do curso. Tem como público-alvo crianças, adolescentes e adultos e fica localizada na Ulbra de São Jerônimo. O Serviço foi criado no Ano de 2010.

### Linha do tempo

| Quando | O que aconteceu |
|---|---|
| Novembro de 2022 | Versão do TCC em Laravel 9 e PHP 8, publicada temporariamente com o ngrok, testada na mostra da universidade. |
| Agosto de 2026 | Retomada do projeto: publicação com Docker e banco na nuvem, primeiro visual próprio, papéis de acesso, trilha de auditoria e verificação em duas etapas em português. |
| Dezembro de 2026 | Laravel 13 e PHP 8.3, testes no GitHub Actions, visual atual e os dois ajustes pedidos no piloto. |

## Antes e depois

| | 2022 (TCC) | Hoje |
|---|---|---|
| Base | Laravel 9 e PHP 8 | Laravel 13 e PHP 8.3 |
| Entrada no sistema | E-mail e senha (Jetstream) | E-mail e senha ou Google, com 2FA opcional em telas próprias (Fortify) |
| Acesso | Permissão de administrador | Papéis de dono, tutor e estagiário, com trilha de auditoria |
| Paciente fora da lista | Excluir | Arquivar |
| Campo "complemento" | Obrigatório | Opcional |
| Tela inicial | Texto corrido | Texto menor, dividido em seções |
| Visual | Bootstrap 5 | Identidade própria, adaptada ao celular |
| Publicação | ngrok, com o computador ligado | Publicação permanente com Docker |
| Banco de dados | MySQL, no computador | PostgreSQL na nuvem |
| Testes | Os que vêm com o Laravel e o Jetstream | Testes próprios, a cada envio de código |

### As telas, lado a lado

As telas de 2022 são o código da época, executado e capturado em 2026 com dados fictícios.

| 2022 | Hoje |
|---|---|
| ![Tela inicial em 2022](docs/telas/inicio.webp) | ![Tela inicial hoje](docs/telas/hoje/inicio.webp) |
| ![Cadastro em 2022](docs/telas/cadastro.webp) | ![Cadastro hoje](docs/telas/hoje/cadastro.webp) |
| ![Entrar em 2022](docs/telas/login.webp) | ![Entrar hoje](docs/telas/hoje/entrar.webp) |
| ![Painel em 2022](docs/telas/painel.webp) | ![Painel hoje](docs/telas/hoje/painel.webp) |

## O que faz

- Página de apresentação da Clínica Escola e do SISAM.
- Formulário de cadastro do paciente, com aviso por e-mail de nova consulta.
- Login e área administrativa liberada por permissão.
- Listagem, busca, visualização, edição e exclusão de pacientes.
- Impressão do contrato de atendimento e termo de consentimento em PDF.
- Tela para ajustar a permissão dos usuários.

## O que pratiquei

Levar um projeto do requisito à entrega: modelagem com migrations, autenticação, controle de permissão, geração de PDF, envio de e-mail e as regras de atendimento da clínica.

## Tecnologias

Laravel 9.37, PHP 8.1, Jetstream 2.12, Livewire 2.10, spatie/laravel-permission 5.5, laravel-dompdf 2.0, Vite 3, Tailwind e Bootstrap 5.

## Como rodar

```bash
git clone https://github.com/E-A-D-S/projeto-final-tcc.git
cd projeto-final-tcc
composer install
npm ci && npm run build
cp .env.example .env
php artisan key:generate
```

No `.env`, configure o banco (MySQL, ou `DB_CONNECTION=sqlite` com o caminho do arquivo em `DB_DATABASE`) e use `MAIL_MAILER=log` com um `MAIL_FROM_ADDRESS` de teste.

```bash
php artisan migrate
php artisan tinker --execute="Spatie\Permission\Models\Permission::findOrCreate('admin'); Spatie\Permission\Models\Permission::findOrCreate('user');"
php artisan serve
```

Crie a conta em `/register` e torne-a administradora:

```bash
php artisan tinker --execute="App\Models\User::where('email','voce@exemplo.com')->first()->givePermissionTo('admin');"
```

## Sobre o projeto

Trabalho de Conclusão de Curso na ULBRA, 2022. Mantido como registro; as versões são as da época.

Em 2026 reorganizei o repositório, revisando os dados de exemplo e a documentação, com IA como ferramenta de apoio nessa revisão.
