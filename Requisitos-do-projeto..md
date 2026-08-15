## Requisitos Funcionais

\
 RF-01:  O sistema deverá ter uma tela de login, com senha e email do médico. \
 RF-02:  Na tela inicial deverá ter um campo para cadastrar/consultar dados do paciente. \
 RF-03:  Com o paciente selecionado, deverá ter um menu com opção de inserção das imagens DICOM de TC. \
 RF-04: O sistema deverá contar com um servidor físico instalado no hospital. \
 RF-05:  Em caso de falha do servidor local, um servidor Amazon EBS, com todos os dados salvos, substituirá o servidor local até que volte ao funcionamento normal. \
 RF-06  O sistema deverá permitir que o médico exporte o laudo em PDF, gerado com base na recomendação do modelo, para anexar ao prontuário do paciente. \
 RF-07: O sistema deverá ser integrado com um modelo de IA que identifica o local com corpo estranho, a probabilidade de ser benigno ou maligno, o grau de avanço e informações correlatas. 

## Requisitos Não Funcionais


 RNF-01:  O sistema deverá funcionar 24h por dia, 7 dias por semana, com inatividade quase zero. \
 RNF-02:  Nenhuma imagem do exame deverá sofrer alteração indevida; após o processamento, deve-se guardar também a imagem original. \
 RNF-03:  Não deverá sofrer perdas indevidas no histórico — deverá fazer backup automático. \
 RNF-04:  O resultado de um laudo sob a imagem deve carregar em poucos minutos. \
 RNF-05:  Ter uma interface intuitiva; o sistema deve funcionar bem em diferentes telas ou locais de uso. \
 RNF-06:  Caso necessário o compartilhamento do exame/imagem, deve haver opção de anonimização automática dos dados do paciente. \
 RNF-07:  Laudo confirmado apenas com visão total do médico com CRM cadastrado. \
 RNF-08:  Em dúvidas sobre o resultado do laudo gerado, sugerir ao médico agenda em aberto para novo exame. \
 RNF-09:  A IA deverá manter padrões mínimos validados de sensibilidade e especificidade, com laudos validados pelo médico, guardando em rede esses acertos para aprendizado contínuo da mesma. 

## Requisitos de Domínio\


 RD-01: O sistema deverá seguir a LGPD. \
 RD-02: Privacidade dos Dados — criptografia de ponta a ponta para acessar dados sensíveis, e os dados devem ser anonimizados para desenvolvimento. \
 RD-03: Histórico de Auditorias — ter uma documentação com todo o histórico de quem acessou e alterou dados médicos. \
 RD-04: Ser regularizado pela Anvisa — a Anvisa deverá aprovar o sistema como Software como Dispositivo Médico (SaMD). \
 RD-05: As imagens e exames deverão seguir o padrão DICOM, usado por hospitais e aparelhos de tomografia. \
 RD-06: O sistema nunca poderá dar um diagnóstico fechado sozinho — a decisão final é sempre do médico; o sistema apenas sugere. \
 RD-07: A classificação do risco do nódulo deverá seguir uma tabela médica já existente, como o Lung-RADS (classificação de uma fonte confiável). 
