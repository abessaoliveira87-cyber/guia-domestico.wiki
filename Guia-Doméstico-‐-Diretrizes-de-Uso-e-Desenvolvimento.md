Guia Doméstico - Diretrizes de Uso e Desenvolvimento
Este Wiki detalha o funcionamento da plataforma Guia Doméstico , uma solução digital desenvolvida para auxiliar o trabalhador doméstico na compreensão de seus direitos e deveres conformar a Lei Complementar nº 150/2015
.
1. Diretrizes de Uso (Manual do Usuário)
A plataforma foi projetada para ser um guia prático e intuitivo. O fluxo principal de utilização segue as etapas abaixo:
Cadastro e Perfil: O acesso inicial exige a criação de um perfil gratuito, onde o trabalhador insere dados básicos (carga, salário e dados de admissão) para gerar um diagnóstico personalizado
.
Diagnóstico Legal: Através da seção "Lei do Emprego", o usuário conhece os pilares da legislação (Registro Formal, Salário Mínimo e Jornada) e verifica se sua situação atual está em conformidade
.
Módulo de Atribuições (CBO): Permite consultar as atividades permitidas para a carga e identificar tarefas extras que podem caracterizar desvio de função
.
Calculadoras Trabalhistas: Ferramentas automatizadas para conferência de:
Folha de Pagamento: Detalhamento de descontos, horas extras e adicionais noturnas
.
Férias e 13º Salário: Simulações de valores brutos e líquidos com base nas tabelas vigentes
.
Rescisão: Cálculo de direitos para diferentes modalidades de desligamento (com ou sem justa causa e pedido de demissão)
.
Previdência e Afastamento: Orientações sobre recolhimentos de INSS/FGTS e o passo a passo para solicitar o Auxílio-Doença diretamente no portal "Meu INSS"
.
Relatório Final: Consolidação de todos os módulos em um painel que pode ser exportado para PDF , funcionalmente como documento de consulta permanente
.
2. Diretrizes de Desenvolvimento
Para manter a integridade e a evolução do projeto, as seguintes diretrizes técnicas devem ser observadas:
Stack Tecnológica: O desenvolvimento utiliza PHP, HTML, CSS, JavaScript e SQL . O framework Bootstrap é obrigatório para garantir a responsividade e o FPDF para a geração dos diagnósticos*.
Banco de Dados: Utilize MySQL 8.2 . Os desenvolvedores devem garantir a separação entre as funções de Cliente (trabalhador) e Administrador (gestão de tabelas de impostos e auditoria) *.
Controle de Versão (GitHub): Todas as contribuições devem ser registradas via commits claros. Versões de pré-lançamento e correções de bugs devem ser documentadas no histórico do repositório para manter a rastreabilidade *.
Design Inclusivo e Linguagem Simples: É obrigatório evitar o "juridiquês". A interface deve priorizar a acessibilidade com fontes legíveis (mínimo 14px), botões amplos e núcleos contrastantes para atender usuários com baixo letramento digital *.
Manutenção de Tabelas: O administrador deve realizar o reajuste anual das tabelas progressivas de INSS e IRRF para garantir a precisão dos cálculos automatizados *.
3. Pontos de Atenção e Segurança
Verificação de Cálculos: Recomenda-se que o usuário utilize as ferramentas do site para confirmar valores recebidos mensalmente
.
Privacidade: Os dados inseridos para o diagnóstico são protegidos por criptografia e usados ​​exclusivamente para o processamento dos direitos trabalhistas
.
Referências: A base legal primária é a Lei 150/2015 , disponível para consulta direta através de links úteis integrados à plataforma
