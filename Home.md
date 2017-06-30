![Logo_senac](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Logo_Senac.jpg)

# Projeto S-Gestão (Aplicativo Móvel de Gestão) 

## Informações básicas
### **Aluno:** Sidnei Oliveira Bandeira  [(sid-bandeira@hotmail.com)](sid-bandeira@hotmail.com)
### **Orientador:** Prof. Dr. Edécio Fernando Iepsen  

## 1. Introdução

<P>O aplicativo S-Gestão tem a finalidade de auxiliar o gestor de empresas nas tomadas de decisões, controlar estoque de mercadorias e acompanhar a movimentação financeira diária de suas empresas.</P>


<P>O projeto consiste em desenvolver:</P>

1- um *Web service* para integração do ERP(*Enterprise Resource Planning*) com o aplicativo S-Gestão; 

2- um aplicativo móvel para consultar informações financeiras, estoque e geração de pedido de compras; 


Será disponibilizado um *web service* que será responsável por alimentar um banco de dados na web que será utilizado pelo aplicativo para exibir as informações ao gestor. Este *web service* será capaz de integrar qualquer sistema de gestão independente da linguagem de programação utilizada, sendo necessário apenas que o sistema gere arquivos no formato JSON(*JavaScript Object Notation*) conforme o layout predefinido.


## 2. Motivação/Justificativa  

O desenvolvimento deste projeto surgiu da necessidade dos gestores terem em mãos as informações de suas empresas em qualquer lugar e a qualquer hora. Foi observado que este nicho do mercado é uma crescente nos dias atuais, desta forma o projeto foi estruturado para permitir a integração com diferentes tipos de sistemas utilizando arquivo JSON por sua facilidade de desenvolvimento e utilização.

## 3. Objetivos  


Para o desenvolvimento deste projeto foram observados os seguinte objetivos:


* ***Objetivo Geral***


Desenvolver um aplicativo móvel para auxiliar as tomadas de decisões e controle das movimentações financeiras e estoque de empresas.



* ***Objetivo Específico***  


<p>Para alcançar o objetivo geral será necessário:</p>

1- Levantar as principais solicitações das empresas

2- Desenvolver uma *web service* para integração do ERP com o banco de dados e do banco de dados com o aplicativo móvel

3- Desenvolver um aplicativo móvel para exibir as informações armazenadas no banco de dados

4- Desenvolver uma rotina de lançamento de pedido de compra de mercadorias empresa-fornecedor

5- Desenvolver rotina de geração e integração via arquivos JSON 

6- Desenvolver controle de acesso para utilização do aplicativo

7- Desenvolver manual com o layout dos arquivos JSON necessários para integração ERP - *Web service* - Aplicativo


## 4. Levantamento de requisitos  

Nesta etapa será abordada as técnicas de levantamento de requisitos bem como os requisitos funcionais e não funcionais.

* ***Técnicas de levantamento de requisitos utilizadas***

1- Observação

2- *Brainstorming*


* ***Requisitos funcionais*** 

1- Persistir dados de usuários

2- Persistir dados de empresas

3- Persistir dados de fornecedores

4- Persistir dados de produtos

5- Persistir dados de posição de saldo de tanques de combustíveis

6- Persistir dados de menus disponíveis por cliente

7- Integrar sistemas via arquivos


* ***Requisitos não funcionais*** 

1- Acesso a Internet

2- Dispositivo móvel(*smartphone* e/ou *tablet*) 

3- Sistema operacional Android (versão mínima 4.4- KitKat)


## 5. Tecnologias utilizadas

Para o desenvolvimento do projeto foram utilizadas as linguagens de programação e banco de dados a seguir conforme figura 1

<p>1- Linguagem de Programação PHP</p>

<p>2- Linguagem de Programação Android </p>

<p>3- Banco de dados Mysql</p>


![Tecnologias4](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Linguagens.png)


                 Figura 1 - Tecnologias


## 6. Diagramas

* ***Modelo ER***



Na Figura 2 temos o modelo de entidade e relacionamento utilizado no projeto

![Modelo ER](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Modelo_ER.png)
    
                 Figura 2 - Modelo de Entidade e Relacionamento

* ***Casos de Uso***


A Figura 3 representa o diagrama de casos de uso, onde temos um ator e as funcionalidades disponibilizadas



![Casos de Uso](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/CasosUso.png)


                Figura 3 - Diagrama de Casos de Uso

## 7. Demonstração do Sistema  


## 8. Artigo/Documentação/APK  

[https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Artigo_SGestao_SidneiBandeira.pdf](https://github.com/sidbandeira/WSgestao/blob/master/imgApresentacao/Artigo_SGestao_SidneiBandeira.pdf)


[https://github.com/sidbandeira/WSgestao/blob/master/DocJava/index.html]
(https://github.com/sidbandeira/WSgestao/blob/master/DocJava/index.html)


[APK do Aplicativo]
(https://drive.google.com/open?id=0B1TgrRDpr_Y-cXktWXg4ZXdkZXM)


## 9. Considerações da Banca

* Ajustes na WiKi

## 10. Cronograma  

| Atividade | Janeiro | fevereiro | Março | Abril | Maio | Junho |
|:----------------------------------------------------------------------:|:-----:|:-----:|:----:|:-----:|:-----:|:------:|
| Desenvolver controle de menus por empresa |  | A | A | C |  |  |
| Desenvolver importação dos arquivos JSON/XML (Persistir dados)| A | A | A | A | C |  |
| Desenvolver tela de Resumo de vendas |  |  |   | P | C |  |
| Desenvolver tela de controle de tanques |  |  | A | C |  |  |
| Desenvolver tela de informações de produtos |  |  |  |  | P | C |
| Desenvolver tela de pedido de compras |  |  |  |A | C |  |
| Desenvolver *web service* | A | A | A | A | A | C |
| Escrever Artigo |  |  |  | A | A | C |
| Modelar Banco de dados | A | A | A | A | A | C |
#####        Legenda:  A - Andamento. C - Concluído. P - Previsão.   
