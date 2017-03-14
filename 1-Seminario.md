![Logo_senac](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Logo_Senac.jpg)

# Projeto S-Gestão (Aplicativo Mobile de Gestão) 

## Informações básicas
##### **Aluno:** Sidnei Oliveira Bandeira  [(sid-bandeira@hotmail.com)](sid-bandeira@hotmail.com)
##### **Orientador:** Prof. Dr. Edécio Fernando Yepsen  

## 1. Introdução

<P>O aplicativo S-Gestão tem a finalidade de auxiliar os gestores das empresas nas tomadas de decisões, controlar estoque de mercadorias e acompanhar a movimentação financeira diária de suas empresas.</P>


<P>O projeto consiste em desenvolver:</P>

a) um web service para integração do ERP(Enterprise Resource Planning) com o aplicativo S-Gestão; 

b) um aplicativo mobile para consultar informações financeiras, estoque e pedido de compras; 


<P>Será disponibilizada um web service que será responsável por alimentar um banco de dados na web que será utilizado pelo aplicativo mobile para exibir as informações ao gestor. Este web service será capaz de integrar qualquer sistema de gestão independente da linguagem utilizada com o aplicativo mobile, sendo necessário apenas que o sistema gere arquivos no formato JSON(JavaScript Object Notation) conforme o layout definido.</P>


## 2. Motivação/Justificativa  

O desenvolvimento deste projeto surgiu da necessidade dos gestores terem em mãos as informações de suas empresas em qualquer lugar e a qualquer hora. Foi observado que este nicho do mercado é uma crescente nos dias atuais, desta forma o projeto foi estruturado para permitir integrar com diferentes tipos de sistemas utilizando arquivo JSON por sua facilidade de desenvolvimento e utilização.

## 3. Objetivos  


* ***3.1  Objetivo Geral***



<p>Desenvolver um aplicativo mobile para auxiliar as tomadas de decisões e controle das movimentações financeiras e estoque de empresas. </p>



* ***3.2 Objetivo Específico***  


<p>Para alcançar o objetivo geral sera necessário:</p>

<p>1- Levantar as principais solicitações das empresas</p>

<p>2- Desenvolver uma web service para integração do ERP com o banco de dados e do banco de dados com o aplicativo mobile</p>

<p>3- Desenvolver um aplicativo mobile para exibir as informações armazenadas no banco de dados</p>

<p>4- Desenvolver uma rotina de lançamento de pedido de compra de mercadorias</p>

<p>5- Desenvolver rotina de geração e integração de arquivos JSON </p>

<p>6- Desenvolver controle de acesso para utilização do aplicativo.</p>

<p>7- Desenvolver manual com o layout dos arquivos JSON necessários para integração ERP-API-Aplicativo</p>

<p>8- Escrever o relatório final.  </p>


## 4. Levantamento de requisitos  

* ***4.1. Técnicas de levantamento de requisitos utilizadas***

<p>1- Observação</p>

<p>2- Brainstorming</p>


* ***4.2 Requisitos funcionais*** 

<P>1- Persistir dados de usuários</P>

<P>2- Persistir dados de empresas</P>

<P>3- Persistir dados de fornecedores</P>

<P>4- Persistir dados de produtos</P>

<P>5- Persistir dados de posição de saldo de tanques de combustáveis</P>

<P>6- Persistir dados de menus disponíveis por cliente</P>

<P>7- Integrar sistemas via arquivos</P>


* ***4.3 Requisitos não funcionais*** 

<p>1- Acesso a Internet </p>

<p>2- Dispositivo mobile </p>

<p>3- Sistema operacional Android (versão minima 4.4- KitKat) </p>


## 5. Tecnologias utilizadas
<p>1- Php (Hypertext Preprocessor)</p>

<p>2- Android </p>

<p>3- Banco de dados Mysql</p>


![Tecnologias4](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Linguagens.png)


## 6. Diagramas

* ***6.1 Modelo ER***

    ###### [Modelo ER](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Modelo_ER.png)
    ![Modelo ER](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Modelo_ER.png)
    
 
* ***6.2 Diagrama de Classe***

    ###### [Diagrama de Classe](http://187.7.106.14:7963/Sidnei/tcc1_portal/wikis/Diagrama_Classe)
    ![Diagrama Classe](http://187.7.106.14:7963/uploads/Sidnei/tcc1_portal/c24eeef168/Diagrama_Classe.PNG)


* ***6.3 Casos de Uso***

    ###### [Casos de Uso](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/CasosUso.png)
    ![Casos de Uso](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/CasosUso.png)



## 7. Cronograma  

| Atividade | Março | Abril | Maio | Junho | Julho | Agosto | Setembro | Outubro | Novembro | Dezembro |
|:----------------------------------------------------------------------:|:-----:|:-----:|:----:|:-----:|:-----:|:------:|:--------:|:-------:|:--------:|:--------:|
| Desenvolver a impressão de boletos bancários |  |  |  |  | P | P |  |  |  |  |
| Desenvolver a impressão de DANFE |  |  |  |  | P | P |  |  |  |  |
| Desenvolver aplicação sincronizador(serviço Windows)  |  | A | P | P | P |  |  |  |  |  |
| Desenvolver cadastro de empresas |  |  | P | P |  |  |  |  |  |  |
| Desenvolver cadastro de usuários |  |  | P | P |  |  |  |  |  |  |
| Desenvolver controle de usuários |  |  |  |  |  |  | P |  |  |  |
| Desenvolver download do arquivo XML |  |  |  |  |  |  | P |  |  |  |
| Desenvolver relatório de contas a receber por empresa |  |  |  |  |  |  |  | P | P |  |
| Desenvolver relatório de contas a receber por cliente |  |  |  |  |  |  |  | P | P |  |
| Desenvolver rotina de levantamento estatístico da utilização do portal |  |  |  |  |  |  |  | P |  |  |
| Desenvolver *Web Service* |  | A | P | P | P |  |  |  |  |  |
| Escrever relatório final |  |  | P | P | P | P | P | P | P | P |
| Levantar as principais solicitações dos clientes | C | C |  |  |  |  |  |  |  |  |
| Levantar os documentos que as empresas pretendem disponibilizar | C | C |  |  |  |  |  |  |  |  |
| Modelar banco de dados | A | A | P |  |  |  |  |  |  |  |
#### Legenda  
A - Andamento.  
C - Concluído.  
P - Previsão.   
