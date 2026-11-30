# Cadastro de Peças 3D — Coisa Boa 67

App web simples para cadastrar peças impressas em 3D e calcular custo, preço sugerido, lucro e margem
(mesmas fórmulas da planilha original).

- **Front-end:** `index.html` estático (sem build), publicado na Vercel.
- **Banco:** Supabase (Postgres). Esquema e regras de acesso em [`supabase/schema.sql`](supabase/schema.sql).
- **Acesso:** qualquer pessoa vê; só quem está logado **e** tem o e-mail na tabela `editores` pode cadastrar, editar ou excluir.

## Adicionar um editor

1. Supabase → Authentication → Users → **Add user** (e-mail + senha, marque *Auto confirm*).
2. Supabase → SQL Editor:
   ```sql
   insert into public.editores (email) values ('pessoa@exemplo.com');
   ```

## Rodar localmente

```bash
npx serve .
```
