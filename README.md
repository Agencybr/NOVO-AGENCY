# NOVA AGENCY — Starter

Protótipo inicial responsivo da presença digital da NOVA AGENCY.

## Abrir
- Abra `index.html` em um navegador moderno.
- Para ver a prévia do painel administrativo, acrescente `#admin` ao endereço local.

## O que já está no protótipo
- Página inicial com identidade azul elétrico e preto.
- Navegação por serviços, projetos, processo e contato.
- Layout responsivo para celular e desktop.
- Formulário de orçamento com validação básica.
- Demonstração local do painel, lendo solicitações salvas no `localStorage` deste navegador.

## Limitações importantes
Esta é uma demonstração de interface, não um sistema de produção. Não há autenticação, banco de dados remoto, envio de e-mail, pagamentos ou permissões reais. Não inserir dados reais ou sensíveis de clientes nesta versão. O painel não deve ser publicado como área administrativa aberta.

## Próxima etapa recomendada
Migrar a interface para Next.js + TypeScript + Tailwind CSS, implementar componentes acessíveis, conectar Supabase (Auth, Postgres e Row Level Security), criar papéis `admin` e `client`, e publicar via Vercel com domínio próprio. Adicionar Three.js de forma progressiva, com alternativa leve para dispositivos móveis.
