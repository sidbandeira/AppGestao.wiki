![Logo_senac](http://187.7.106.14:7963/uploads/Sidnei/tcc1_portal/1f7439b7d1/Logo_senac.jpg)

# Projeto Portal Integrador 

## Informações básicas
##### **Aluno:** Sidnei Oliveira Bandeira  [(sid-bandeira@hotmail.com)](sid-bandeira@hotmail.com)
##### **Orientador informal:** Prof. Dr. Edécio Fernando Yepsen  

## 1. Introdução

<P>O portal integrador visa disponibilizar ao consumidor de forma centralizada informações das compras por ele realizadas em determinadas empresas, possibilitando a reimpressão de boletos bancários e DANFE, emissão de relatórios de contas a receber e download do arquivo XML da NF-e (nota fiscal eletrônica) e NFC-e (nota fiscal de consumidor eletrônica).</P>


<P>O projeto consiste em desenvolver:</P>

a) um serviço, instalado como serviço do Windows, no servidor de dados da empresa contratante; 

b) um Web service para integração dos sistemas; 

c) um portal para consulta pelos clientes. 


<P>A empresa disponibilizará as informações de clientes mediante seleção no próprio ERP e o serviço deverá ficar verificando se existem  dados para serem enviados ao Web service. Este por sua vez será responsável por gravar as informações em um servidor web.
Será desenvolvido um portal onde  os clientes poderão acessar as informações disponibilizadas separadas por empresa ou de forma centralizada.</P>


## 2. Motivação/Justificativa  

O desenvolvimento deste projeto surgiu da necessidade de empresas terem um local que possibilite a seus clientes o acesso as informações e serviços que hoje eles só dispõem localmente na empresa, tais como, reimpressão de boletos bancários, relatórios de contas a receber ou ate mesmo a reimpressão de uma DANFE.

## 3. Objetivos  


* ***3.1  Objetivo Geral***



<p>Desenvolver um portal em que as empresas possam disponibilizar reimpressão de boletos bancários, reimpressão de DANFE e relatórios a seus clientes. 



* ***3.2 Objetivo Específico***  


<p>Para alcançar o objetivo geral sera necessário:</p>

<p>1- Levantar as principais solicitações de cliente;</p>

<p>2- Levantar os tipos de documentos que as empresas possam disponibilizar;</p>

<p>3- Desenvolver a reimpressão de boletos bancários.</p>

<p>4- Desenvolver a reimpressão de DANFe.</p>

<p>5- Disponibilizar o download de arquivo XML da NF-e.</p>

<p>6- Desenvolver *Web Service* para troca de informações portal-empresa.</p>

<p>7- Desenvolver uma rotina para levantamento estatístico da utilização do portal.</p> 

<p>8- Escrever o relatório final.  


## 4. Levantamento de requisitos  

* ***4.1. Técnicas de levantamento de requisitos utilizadas***

<p>1- Observação</p>

<p>2- Brainstorming</p>


* ***4.2 Requisitos funcionais*** 

<P>1- Cadastrar usuários;</P>

<P>2- Cadastrar empresas;</P>

<P>3- Criar controle de usuário;</P>

<P>4- Reimprimir boletos bancários;</P>

<P>5- Reimprimir Danfe;</P>

<P>6- Baixar arquivo XML;</P>

<P>7- Gerar relatório contas a receber por cliente;</P>

<P>8- Gerar relatório contas recebidas por cliente;</P>



* ***4.3 Requisitos não funcionais*** 

<p>1- Acesso a Internet;</p>

<p>2- Navegadores Google Chrome e ou Mozilla FireFox;</p>


## 5. Tecnologias utilizadas
<p>1- ASP.NET</p>

<p>2- Entity Framework</p>

<p>3- Banco de dados PostgreSQL</p>

<p>4- Bootstrap</p>

![Tecnologias4](http://187.7.106.14:7963/uploads/Sidnei/tcc1_portal/a74947023b/Tecnologias4.png)


## 6. Diagramas

* ***6.1 Modelo ER***

    ###### [Modelo ER](http://187.7.106.14:7963/Sidnei/tcc1_portal/wikis/Modelo_ER)
    ![Modelo ER](http://187.7.106.14:7963/uploads/Sidnei/tcc1_portal/239ac7f390/Modelo_ER.png)
    
 
* ***6.2 Diagrama de Classe***

    ###### [Diagrama de Classe](http://187.7.106.14:7963/Sidnei/tcc1_portal/wikis/Diagrama_Classe)
    ![Diagrama Classe](http://187.7.106.14:7963/uploads/Sidnei/tcc1_portal/c24eeef168/Diagrama_Classe.PNG)


* ***6.3 Casos de Uso***

    ###### [Casos de Uso](http://187.7.106.14:7963/Sidnei/tcc1_portal/wikis/Diagrama_Casos_Uso)
    ![Casos de Uso](http://187.7.106.14:7963/uploads/Sidnei/tcc1_portal/7e78ac533b/Casos_de_Uso.PNG)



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
