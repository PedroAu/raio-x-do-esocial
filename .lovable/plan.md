# Atualização do Raio-X do eSocial

## Objetivo
Tornar a metáfora do diagnóstico específica para o eSocial, apresentar Ester Lima com autoridade comprovada e usar sua foto profissional com um tratamento natural.

## Nova imagem principal
- Substituir a radiografia do braço por uma folha de pagamento radiografada em ambiente de negatoscópio.
- Representar registros e linhas da folha como estruturas luminosas em azul, com uma divergência pontual destacada em dourado.
- Manter a leitura da cadeia Cadastro → Folha → eSocial e o texto de apoio já existente na página.
- Evitar textos pequenos inventados dentro da imagem; os nomes e mensagens legíveis continuam no conteúdo da página.
- Gerar a arte em formato horizontal, revisar o resultado e adaptá-la ao painel atual em computador e celular.

## Foto de Ester Lima
- Usar o retrato profissional enviado, com correção discreta de luz, nitidez e enquadramento e suavização do fundo.
- Preservar rosto, expressão, cabelo, roupa e aparência natural, sem rejuvenescimento ou mudança de traços.
- Substituir as iniciais e o aviso de espaço reservado pela foto tratada, com texto alternativo adequado.
- Ajustar somente a moldura e as proporções necessárias para que o retrato fique bem apresentado em todas as telas.

## Biografia com autoridade
Atualizar a seção “Quem assina o laudo” com esta apresentação:

> Ester Lima Pereira é advogada, consultora trabalhista e previdenciária, com mais de 29 anos de atuação profissional e mais de 19 anos como palestrante e instrutora corporativa.
>
> Especialista em Direito do Trabalho e Previdenciário e em Direito Empresarial, atua com eSocial, auditoria de folha de pagamento, compliance trabalhista e rotinas de Departamento Pessoal.
>
> Diretora da RH Cursos e Treinamento Empresarial, capacita gestores, servidores públicos e profissionais de RH/DP, unindo profundidade técnica a uma linguagem clara e aplicada à rotina de órgãos públicos e empresas privadas.

- Incluir os destaques “29+ anos de atuação”, “19+ anos como instrutora” e “OAB-DF 13.220”, todos sustentados pelo currículo enviado.
- Remover o aviso de biografia pendente.
- Não acrescentar resultados, títulos ou experiências que não constam no material fornecido.

## Etapas
1. Gerar e inspecionar a nova folha radiografada.
2. Tratar e inspecionar o retrato, comparando-o com a foto original.
3. Disponibilizar as duas imagens como assets e atualizar a abertura e a seção da especialista.
4. Revisar a bio e os destaques profissionais contra o currículo.
5. Verificar no navegador em computador e celular: imagens, enquadramentos, textos, ausência de rolagem horizontal e funcionamento dos controles existentes.
6. Registrar o material de Ester Lima como recebido e concluir a pendência atual.

## Detalhes técnicos
- Usar o fluxo de geração e edição do `media-cli`, mantendo os arquivos brutos fora do repositório e referenciando os resultados por ponteiros `.asset.json`.
- Atualizar `src/routes/index.tsx` e apenas os estilos relacionados em `src/styles.css`, preservando os tokens visuais existentes.
- Não alterar WhatsApp, perguntas frequentes, oferta, garantia, limites do serviço ou demais seções.
- Não são necessários banco de dados, autenticação ou novas integrações.
