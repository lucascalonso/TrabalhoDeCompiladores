Se for compilar do zero (gitignore  bloqueia executável ao passar no GitHub)

cd TrabalhoDeCompiladores

g++ src/*.cpp src/yacc.tab.c -Iinclude -o compilador.exe

Para rodar o executável. Instancias para experimento estão na pasta tests

Rodando o teste_ok.cm 

.\compilador.exe tests\teste_ok.cm
