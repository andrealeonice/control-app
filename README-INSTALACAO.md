# Minha Evolução — PWA para iPhone

## Instalação no iPhone
Este projeto precisa ser publicado em um endereço HTTPS para que o Safari permita instalar como PWA e ativar o funcionamento offline.

### Publicar pelo iPhone usando GitHub Pages
1. No Safari, entre em https://github.com e crie uma conta ou entre na sua.
2. Crie um repositório público chamado `minha-evolucao`.
3. Abra o repositório > Add file > Upload files.
4. Envie `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png` e `icon-512.png` (extraídos deste ZIP).
5. Faça Commit changes.
6. Vá em Settings > Pages.
7. Em Build and deployment, escolha Deploy from a branch; branch `main`, pasta `/ (root)`; Save.
8. Aguarde a publicação. O endereço será parecido com `https://SEU-USUARIO.github.io/minha-evolucao/`.
9. Abra esse endereço no Safari do iPhone.
10. Toque em Compartilhar > Adicionar à Tela de Início > Adicionar.

Os nomes dos menus podem variar conforme idioma/versão do GitHub.

## Recursos
- Agenda semanal definida para fisioterapia segunda/quarta/sexta e academia terça/quinta/sábado.
- Registro de sessões, duração, esforço, exercícios e observações.
- Medidas corporais, braços direito/esquerdo, cintura e abdômen.
- Registro de sintomas do joelho e lipedema.
- Histórico de dinamometria com cálculo de assimetria.
- Backup e restauração em JSON.
- Cache offline básico após a primeira abertura.

## Privacidade e limites
Os registros ficam no armazenamento local do navegador (localStorage). Eles não são enviados a um servidor, mas podem ser perdidos se os dados do site forem apagados ou se o navegador for redefinido. Use Exportar backup JSON regularmente e guarde o arquivo no app Arquivos/iCloud Drive.

Esta versão web não tem acesso direto ao HealthKit/Apple Health. A integração nativa exige app iOS com HealthKit e permissões concedidas no iPhone. A integração com o Calendário Apple também não está conectada nesta versão.

O app é um diário de acompanhamento, não um dispositivo médico nem substituto de profissionais de saúde.
