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

![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/d5f64f3d-77a2-4b58-8ada-ea8879ba7cc0)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/aa9c4a2f-59ed-454e-8a72-f468fca5d72b)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/6ddd67f0-c433-4818-9f15-f70d145b6261)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/a8ba35bc-0f76-45a7-bb09-a195c6cb5129)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/5a1959ea-8515-401b-9437-45b8f8f60e49)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/64b8c151-f812-44da-a8b5-96910ff13f0f)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/9dd19bf1-b313-4883-8f68-2a1a3efb654f)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/28500939-34a1-4be2-9c01-b704e0658712)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/e1a7b220-e88a-455b-ad4d-fc8f247c574c)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/240a740d-7cc3-4c39-a66c-fdb46a18b46a)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/7d8b73cd-9f6c-476a-9054-2f84f93b130b)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/69137467-42e0-4e6e-bc8c-e3060c18bde0)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/7cbb42d6-58a4-4380-911d-fa449bed888e)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/3ecd8e8f-240e-4b9f-8dc7-e3c7d2bc46b7)
        


      > Com o painel de controle do XAMPP aberto
        Clique no botão start do Apache, aguarde ficar verde
        Clique no botão start do MySQL, aguarde ficar verde

      > Observação:
        Com o serviço do Apache iniciado, você abrir o seu navegador de internet, e no campo ca URL digitar localhost e confirmar com Enter
        Deverá ser exibida a página web "Welcome to XAMPP", confirmando que a instalação está correta e o serviço web operante.
        
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/3e6bca84-1d02-4c6b-b306-02e4ced32396)
![image](https://github.com/sandersbr/gestao_de_defeitos_e_testes_com_Mantis_e_TestLink/assets/8373893/d042925e-85fd-496d-84aa-859d2e08227b)




    • MANTIS
      > sugestão de vídeo (https://www.youtube.com/watch?v=usqMCk7GWiI)


    • TESTLINK
      > sugestão de vídeo (https://youtu.be/RkwGCPZLn3I?list=PLOzQG53jjfc7o6kMjKXMyhnMEmXoyZBm-)