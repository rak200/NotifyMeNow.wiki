Para utilizar o **NotifyMeNow** é necessário realizar duas etapas:

### Etapa 1
É necessário criar a estrutura de pastas (&bullet;) e arquivos (&diams;) da seguinte forma:

&diams; bin

&nbsp; &nbsp; &diams; lib

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &bullet; NotifyMeNow_-_Reader.jar

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &bullet; feedparser-0.1.jar

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &bullet; javax.mail.jar

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &bullet; jdom-1.1.3.jar

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &bullet; sqlite-jdbc-3.16.1.jar

&nbsp; &nbsp; &bullet; NotifyMeNow_-_Admin.jar

&nbsp; &nbsp; &bullet; NotifyMeNow_-_Service.jar

&diams; db

&nbsp; &nbsp; &bullet; DDL.sql

&diams; log

&bullet; config.properties

### Etapa 2
Ajustar o arquivo config.properties, as propriedades disponíveis são as seguintes:
* **banco_dados_tipo**: define o tipo do banco de dados, valores disponíveis banco de dados, valores disponíveis: **sqlite**.
* **banco_dados_pasta**: caminho relativo da pasta do banco de dados, valor padrão: **../db**.

* **pasta_log**: caminho relativo da pasta do banco de dados, valor padrão: **../log**.  

* **email_detinatario**: informar o e-mail do destinatário das notificações.
* **email_rementente**: e-mail do remetente.
* **email_remetente_senha**: senha do remetente.
* **email_smtp**: servidor de e-mail, usar **smtp.gmail.com** se Gmail.
* **email_porta**: porta do servidor de e-mail, usar **587** para Gmail.

* **intervalo_verificacao**: quantidade de horas entre as verificações do serviço.
* **limite_dias**: define a quantidade de dias que feeds antigos serão considerados.
