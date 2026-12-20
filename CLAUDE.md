# AMR Trail Team APP
PWA em português de Portugal (ver "PADROES PARA APPS PWA NO GITHUB PAGES.md", fora do git).
- App: este repositório (`amr-trail-team-app`), Pages em https://ruifojocaetano.github.io/amr-trail-team-app/
- Dados: repositório público `amr-trail-team-dados`. A app escreve ficheiros `acoes/AAAA-MM/*.json` pela API do GitHub (chave em `#chave=`);
  o Action `compilar.yml` gera `data.json`, que a app lê. Tipos de ação: evento, editar, apagar, vou, naovou.
- Chave: fine-grained token só para `amr-trail-team-dados`, Contents read/write, 1 ano. Anotar a data de expiração.
- Prefixos: localStorage `trail_`, caches `trail-`. Subir `C` em sw.js a cada publicação.
