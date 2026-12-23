# Clínica ULBRA: gestão de pacientes (versão do TCC)

Sistema web para a Clínica Escola de Psicologia da ULBRA: formulário de entrada de pacientes, área administrativa protegida e geração dos documentos em PDF.

> Esta é a versão entregue como Trabalho de Conclusão de Curso em 2022. A versão atual está em **[E-A-D-S/clinica-ulbra](https://github.com/E-A-D-S/clinica-ulbra)**.

![Painel com os pacientes cadastrados](docs/telas/painel.webp)

## O que faz

- Página de apresentação da Clínica Escola e do SISAM.
- Formulário de cadastro do paciente, com aviso por e-mail de nova consulta.
- Login e área administrativa liberada por permissão.
- Listagem, busca, visualização, edição e exclusão de pacientes.
- Impressão do contrato de atendimento e termo de consentimento em PDF.
- Tela para ajustar a permissão dos usuários.

| Apresentação | Formulário de entrada |
|---|---|
| ![Página de apresentação](docs/telas/inicio.webp) | ![Formulário do paciente](docs/telas/cadastro.webp) |

![Tela de login](docs/telas/login.webp)

## O que mudou na versão atual

- Laravel 9 e Jetstream deram lugar a Laravel 13 com Fortify, e entrada também com Google.
- Papéis (dono, tutor, estagiário), trilha de auditoria e conta de demonstração somente leitura.
- Validação no servidor, senhas com Argon2id, cabeçalhos de segurança e testes automáticos no GitHub Actions.
- Interface redesenhada, sem etapa de build, com deploy em Docker.

## O que pratiquei

Levar um projeto do requisito à entrega: modelagem com migrations, autenticação, controle de permissão, geração de PDF, envio de e-mail e as regras de atendimento da clínica.

## Tecnologias

Laravel 9.37, PHP 8.0.2 a 8.1, Jetstream 2.12, Livewire 2.10, spatie/laravel-permission 5.5, laravel-dompdf 2.0, Vite 3, Tailwind e Bootstrap 5.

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
