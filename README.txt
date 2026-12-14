PONTEIROS DO AMOR 2026 — SITE ESTÁTICO PARA VERCEL

ESTRUTURA
- index.html: página do dashboard
- dados.js: números atuais e chave PIX
- assets/qr-pix.png: QR Code
- assets/card-campanha.webp: identidade visual da campanha

PUBLICAÇÃO
1. Entre em https://vercel.com/new
2. Crie/entre na sua conta Vercel.
3. Crie um repositório GitHub com os arquivos desta pasta OU importe esta pasta usando Vercel CLI.
4. Para projeto estático, deixe Framework Preset como Other e Build Command/Output Directory vazios (ou Output Directory = .).
5. Faça Deploy. A Vercel gera o link público.

ATUALIZAÇÃO DOS NÚMEROS
Edite dados.js:
total: total arrecadado em reais (número, sem R$)
internas: quantidade de doações internas
externas: quantidade de doações externas
participantes: quantidade de colaboradores únicos que doaram
integrantes: total de integrantes do grupo
Depois faça novo deploy. O site não lê automaticamente um Excel local; para atualização automática a partir da planilha será necessário conectar uma fonte online, como Google Sheets, e configurar essa integração.

DADOS INICIAIS:
R$ 1.370,00; 17 internas; 9 externas; 26 doações; 47 integrantes no grupo; 17 das 26 doações são internas (65,4%).
