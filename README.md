# Página de vendas: CIF Aplicada à Perícia Médica (alunos)

Endereço: https://cif1.caepe.com.br

Oferta: R$ 497 ou em até 10x de R$ 49,70, válida até 31/12/2026.

A página está com `noindex`: não deve aparecer no Google, mas abre para quem tiver o link.

## Antes de publicar

Teste o botão de matrícula até o checkout. As UTMs do anúncio são repassadas ao checkout automaticamente.

## Publicar

1. **GitHub**: crie um repositório público e envie o *conteúdo* desta pasta (não a pasta em si). O `index.html` e o `CNAME` ficam na raiz. O `.nojekyll` é oculto no Mac (Cmd + Shift + . para ver) e é opcional.
2. **Pages**: Settings > Pages > Deploy from a branch > `main` e `/ (root)` > Save.
3. **Cloudflare** (zona caepe.com.br) > DNS > Add record: tipo `CNAME`, nome `cif1`, destino `SEU-USUARIO.github.io`, **DNS only (nuvem cinza)**.
4. **Domínio**: Settings > Pages > Custom domain = `cif1.caepe.com.br`. Aguarde "DNS check successful".
5. Marque **Enforce HTTPS** quando liberar.
6. **Teste**: abra a página, clique no botão de matrícula, confira o Pixel com o Meta Pixel Helper e cole o link no WhatsApp para ver a prévia.

Se o DNS de caepe.com.br não estiver no Cloudflare, crie o mesmo registro CNAME no painel onde ele está.

## Rastreamento

- Meta Pixel 733066284454549 (PageView)
- Google Tag Manager GTM-567WKM8W

O evento de compra é configurado no checkout. Nunca coloque o token da API de Conversões no HTML.

## Depois de 31/12/2026

A oferta não sai do ar sozinha. Atualize no `index.html` as menções a Natal, a data de 31/12/2026, os preços e o `validThrough` dos dados estruturados.
