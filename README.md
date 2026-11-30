Se for compilar do zero (gitignore  bloqueia executável ao passar no GitHub)

g++ src/*.cpp src/yacc.tab.c -Iinclude -o compilador.exe

Para rodar o executável.

Rodando o teste_ok.cm 

Instancias para experimento estão na pasta tests
.\compilador.exe tests\teste_ok.cm
