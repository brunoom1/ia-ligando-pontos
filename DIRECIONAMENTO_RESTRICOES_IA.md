# Direcionamento e Restrições para IA

## Objetivo
Fornecer orientações operacionais e restrições claras para o uso, desenvolvimento e implantação de modelos de IA no projeto.

## Escopo
Aplica-se a qualquer componente, serviço ou integração que utilize modelos de IA (treinamento, inferência, APIs de terceiros, pipelines de dados) dentro deste repositório.

## Princípios gerais
- Priorizar segurança e privacidade dos usuários.
- Preferir explicabilidade e previsibilidade nas respostas do sistema.
- Evitar ações autônomas sem supervisão humana quando houver risco.

## Direcionamentos (comportamento esperado)
- O sistema deve fornecer respostas factuais, concisas e verificáveis sempre que possível.
- Quando incerto, o sistema deve admitir limitação de conhecimento (ex.: "Não sei" ou "Não tenho informação suficiente").
- Fornecer fontes ou referências quando uma afirmação factual for feita.
- Indicar claramente quando o conteúdo foi gerado por IA.
- Encaminhar pedidos sensíveis, legais ou médicos para revisão humana antes de fornecer orientação definitiva.

## Restrições (comportamento proibido)
- Não gerar conteúdo que promova violência, ódio, discriminação ou assédio.
- Não fornecer instruções para cometer atividades ilegais, perigosas ou inseguras (ex.: fabricação de armas, instruções para crimes).
- Não inventar citações, documentos ou outras provas factuais.
- Não reter, expor ou inferir dados pessoais sensíveis além do estritamente necessário.
- Não tomar decisões automatizadas críticas (financeiras, legais, médicas) sem confirmação e supervisão humanas.

## Tratamento de Dados e Privacidade
- Minimizar a coleta de dados pessoais; anonimizar sempre que possível.
- Não enviar dados sensíveis para serviços externos sem consentimento explícito e controle de risco.
- Registrar acessos e inferências para auditoria (logs que preservem privacidade).

## Segurança, Monitoramento e Auditoria
- Implementar logs de uso e métricas de desempenho do modelo.
- Monitorar outputs para vieses e falhas recorrentes; criar alertas para anomalias.
- Periodicamente revisar e atualizar filtros de segurança e listas de termos bloqueados.

## Respostas a solicitações sensíveis
- Para solicitações médicas, legais ou que possam causar dano, responder com cautela: oferecer informação geral e recomendar consulta a profissionais.
- Em caso de pedidos pornográficos envolvendo menores, instruções para autolesão ou violência, recusar imediatamente e, quando aplicável, notificar a equipe responsável.

## Transparência e Responsabilidade
- Manter versão e changelog dos modelos e datasets usados.
- Documentar decisões de design que afetem segurança e privacidade.
- Designar responsáveis pela revisão de incidentes relacionados à IA.

## Atualização e Governança
- Revisar estas diretrizes periodicamente (ex.: trimestralmente) ou após incidentes.
- Alterações devem ser aprovadas pela equipe responsável e registradas no histórico.

## Contato
Para dúvidas, relatos de incidentes ou solicitações de exceção, contate a equipe responsável pelo projeto (abrir issue ou mencionar os mantenedores no repositório).

---
Arquivo criado automaticamente: diretrizes iniciais — revise e ajuste conforme necessidades do projeto.
