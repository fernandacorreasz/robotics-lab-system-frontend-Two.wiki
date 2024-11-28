1. Apresentação
Objetivo
O projeto visa desenvolver um sistema de controle centralizado para o laboratório de robótica do centro acadêmico. Este sistema otimiza a gestão de recursos, monitoramento de atividades e suporte a alunos e laboratoristas.

2. Motivação
Autonomia Acadêmica: Auxiliar alunos na utilização dos recursos do laboratório, reduzindo a dependência de suporte imediato.
Otimização de Recursos: Simplificar a gestão de inventário e empréstimos de equipamentos, minimizando perdas.
Colaboração: Estimular a troca de conhecimentos através de um fórum integrado e biblioteca de tutoriais.

Modelagem de Dados
![robotics_lab_system - public](https://github.com/user-attachments/assets/c91ab3b7-7a04-4f57-964d-5751ee519f9b)

3. Arquitetura do Projeto
O sistema segue a arquitetura camada MVC (Model-View-Controller):

Frontend: Desenvolvido em React com TypeScript, responsável pela interface do usuário.
Backend: Desenvolvido em Spring Boot, gerenciando a lógica de negócios e acesso ao banco de dados.
Banco de Dados: Utiliza PostgreSQL, gerenciado por Flyway para controle de versões.
Containerização: Docker para garantir consistência em diferentes ambientes.

Monitoramento: 
Integração com Datadog e Sonar para análise e monitoramento contínuo.

![image](https://github.com/user-attachments/assets/d3be700a-d921-4d8c-ab3a-e443833f6571)


4. Requisitos do Projeto
* Cadastro de Usuários: Permitir o registro de diferentes tipos de usuários com permissões específicas.
*Gestão de Componentes: Inclusão, edição, exclusão e consulta de componentes eletrônicos.
* Empréstimos e Devoluções: Registro detalhado de empréstimos e devoluções de itens.
* Monitoramento de Atividades: Rastrear e registrar ações realizadas no laboratório.
* Biblioteca de Tutoriais: Acesso a vídeos e textos explicativos sobre componentes.
* Fórum: Ferramenta para troca de conhecimento e resolução de dúvidas.

5. Ferramentas, Dependências e Configurações
* Backend
* Java 17
* Spring Boot 3.2
* PostgreSQL 12.22
* Flyway: Controle de versão do banco de dados.
* Swagger: Documentação interativa para API.
* JUnit/Mockito: Testes automatizados.

Frontend
* React 18
* TypeScript
* Ant Design: Componentes visuais.
* Axios: Comunicação com API.

 Monitoramento e Deployment
* Docker: Gerenciamento de containers.
* Datadog: Monitoramento do sistema.
* Azure Cloud: Hospedagem do sistema.

Fluxo da interação com a aplicação e usuário 
![image](https://github.com/user-attachments/assets/c5375b22-95d6-4778-8aac-61cd08eb66ea)

 Monitoramento
![image](https://github.com/user-attachments/assets/4cfc7a88-49aa-417c-b03b-8c7384c641b4)
![image](https://github.com/user-attachments/assets/0d68adb2-5d48-4bab-8bce-8cf22efd80a4)
![image](https://github.com/user-attachments/assets/3cde6330-cd5d-4d11-ba3f-a35cd3db5071)


6. Conclusão
Este sistema representa uma solução robusta para gestão de laboratórios acadêmicos, otimizando a experiência de alunos e laboratoristas. Com ferramentas modernas e uma arquitetura bem definida, ele oferece suporte à colaboração, autonomia e eficiência na gestão de recursos.