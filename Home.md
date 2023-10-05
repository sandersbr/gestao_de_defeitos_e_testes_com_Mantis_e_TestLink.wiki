Welcome to the gestao_de_defeitos_e_testes_com_Mantis_e_TestLink wiki!

https://www.devmedia.com.br/aprimorando-a-gestao-de-defeitos-e-testes-com-mantis-e-testlink/37298
https://www.youtube.com/watch?v=RkwGCPZLn3I

Olá galera! 

Primeiramente muitíssimo obrigado por estar aqui! Estou muito por ter conseguido realizar essa etapa de instalação do ambiente de gestão de testes e bugs utilizando as seguintes aplicações XAMPP, Testlink e Mantis!

Sendo extremamente objetivo posso dizer que o XAMPP é um pacote de instalação que possui as ferramentas que precisamos para o funcionamento do Mantis e Testlink. Essas ferramentas são:

• Apache, que é um servidor web local
• MySQL, que é o banco de dados que nossas aplicações vão usar
• PHP, é a tecnologia de linguagem de programação voltada para o desenvolvimento de aplicações para a web e criar sites. Em nosso caso testlink e mantis.

É muito importante que siga exatamente os passos que vou informar pois eu perdi muito tempo tentando operacionalizar e integrar o funcionamento dessas ferramentas enfrentando problemas de instalação e de contabilidade de versões.

Mas relaxa aí que os passos vão ser bem simples:

AMBIENTE:

    • SISTEMA OPERACIONAL: Windows 10;
    • XAMPP: xampp-windows-x64-5.6-40-1-VC11-installer.exe
    • MANTIS BUG TRACKER: mantisbt-1.2.0rc2.zip
    • TESTLINK: testlink-1.9.0.zip

DOWNLOAD:

    • WINDOWS
      > É provável que você já utilize o sistema operacional Windows mas caso seja de seu interesse fazer o download através do site oficial da microsoft.


    • XAMPP
      > Copie a url abaixo e cole em seu navegador de internet
        Será aberto o site do SourgeForce, aguarde alguns instantes e ocorrerá o download de forma automática em seu navegador
        Poderá ocorrer de ser exibida janela para que você escolha a pasta de seu computador em que deverá ocorrer o download

      > URL para download
        > https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/5.6.40/xampp-windows-x64-5.6.40-1-VC11-installer.exe/download
        Nome do programa que deverá ocorrer o download
        > xampp-windows-x64-5.6.40-1-VC11-installer.exe

      > Observação importante
        > SourceForge é um repositório de código fonte baseado em Web. Ele atua como um centro para desenvolvedores gerenciarem projetos livres e de código aberto colaborativamente. 

    • MANTIS
      > Copie a url abaixo e cole em seu navegador de internet
        Será aberto o site do SourgeForce, aguarde alguns instantes e ocorrerá o download de forma automática em seu navegador
        
      > URL para download
        > https://sourceforge.net/projects/mantisbt/files/mantis-development/1.2.0rc2/mantisbt-1.2.0rc2.zip/download
        Nome do programa que deverá ocorrer o download
        > mantisbt-1.2.0rc2.zip


    • TESTLINK
      > Copie a url abaixo e cole em seu navegador de internet
        Será aberto o site do SourgeForce, aguarde alguns instantes e ocorrerá o download de forma automática em seu navegador
        
      > URL para download
        https://sourceforge.net/projects/testlink/files/TestLink%201.9/TestLink%201.9.0/testlink-1.9.0.zip/download
        Nome do programa que deverá ocorrer o download
        > testlink-1.9.0.zip

INSTALAÇÃO:

    • XAMPP: 
      > A instalação é muuuito simples:
        Inicie a instalação executando o xampp-windows-x64-5.6.40-1-VC11-installer.exe
        Basicamente siga clicando em next, tomando atenção nos seguintes pontos
        A instalação irá criar uma pasta no caminho C:\xampp
        Serão instalados o APACHE, MYSQL e PHP no mímimo, mas voce pode deixar todas as opções marcadas que não haverá problema nenhum.
        Quando forem exibidas imagens de coisas como Drupal Joomla e WordPress, desmarque o checkbox pois neste momento não queremos realizar a instalação disso, pois não é nosso propósito.
        Aguarde o processo de desempacotamento e instalação 
        E por fim pode deixar marcado o check box que contém o seguinte texto "start the Control Panel now" pois queremos que seja iniciado e aberto o painel de controle do XAMPP

      > Com o painel de controle do XAMPP aberto
        Clique no botão start do Apache, aguarde ficar verde
        Clique no botão start do MySQL, aguarde ficar verde

      > Observação:
        Com o serviço do Apache iniciado, você abrir o seu navegador de internet, e no campo ca URL digitar localhost e confirmar com Enter
        Deverá ser exibida a página web "Welcome to XAMPP", confirmando que a instalação está correta e o serviço web operante.
        
