# Natal com o Pai Natal

Site estático (um único ficheiro `index.html`) para criar uma mensagem de Natal personalizada com fotografias, música e vídeo para descarregar. Não precisa de instalação nem de build.

## Ficheiros

- `index.html`: o site completo (HTML, CSS, JavaScript e o vídeo de fundo embutido)
- `vercel.json`: configuração simples para a Vercel
- `.gitignore`: ficheiros que o Git deve ignorar
- `README.md`: estas instruções

## Publicar no GitHub (pelo site, sem terminal)

1. Entra em github.com e carrega em **New repository**.
2. Nome sugerido: `natal-pai-natal`. Escolhe **Public** ou **Private** e cria o repositório.
3. Carrega em **uploading an existing file**.
4. Arrasta para lá os 4 ficheiros desta pasta (não a pasta em si) e carrega em **Commit changes**.

## Publicar na Vercel

1. Entra em vercel.com e inicia sessão com a conta do GitHub.
2. Carrega em **Add New… > Project** e escolhe o repositório `natal-pai-natal`.
3. Em **Framework Preset** deixa **Other**. Não preenchas Build Command nem Output Directory.
4. Carrega em **Deploy**. Em cerca de um minuto tens um endereço `.vercel.app`.
5. Para usar um domínio próprio: **Settings > Domains**.

Sempre que alterares `index.html` no GitHub, a Vercel publica a nova versão sozinha.

## Antes de divulgar

- O vídeo de fundo é uma pré-visualização do iStock, com marca de água. Substitui-o pela versão licenciada.
- As fotografias e o vídeo criados pelas famílias ficam só no dispositivo de cada pessoa. Nada é enviado para o servidor.
- O vídeo descarregado inclui fotografias, texto e música. A voz do Pai Natal só se ouve durante a criação e a pré-visualização.
