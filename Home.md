**_Aviso rápido ao Professor Eleudson_**:
Eu não consegui de fato gravar minha voz e o vídeo, o computador do meu irmão está queimado infelizmente, e o meu possivelmente a placa de áudio dele queimou, já que não está saindo nenhum tipo de áudio ou voz dele, mil desculpas pelo atraso e pelo inconveniente, e uma das maiores dificuldade que eu tive foi a parte da janela, lidar onde ela vai começar e terminar, onde os caracteres tem que ser posicionados, tudo isso foi bem ruim no começo, mas pelo visto eu estou pegando o jeito já. Abaixo tem algumas explicações sobre as funções do código, obrigado e até mais.

**EXPLICAÇÕES SOBRE AS FUNÇÕES** : 


Este código implementa uma biblioteca de funções para criar e manipular telas de terminais em modo texto. Esse recurso permite exibir texto, números e caracteres em locais específicos da tela e ler strings, números inteiros e  decimais fornecidos pelo usuário.
   A biblioteca contém os seguintes recursos principais:   - `limpar_tela()`: Limpa a tela do terminal e deixa em branco.  
- position_cursor(int row, intColumn): Coloca o cursor do terminal em uma posição definida pelas coordenadas de linha e coluna.
 - `print_character(int line, int column, char character)`: Imprime um caractere no local especificado na  tela.  
- `print_string(int line, int column, const char* string)': Imprime uma string no local especificado da tela.  
- "print_integer(int row, int column, int number)": Imprime um  inteiro no local da tela especificado. 
- "print_decimal(int line, int column, float)": Imprime um número decimal no local da tela especificado.  

A biblioteca também possui funções especiais para executar tarefas relacionadas à interface do usuário, como:   
- `initializar_tela()`: Inicializa a tela do terminal com as configurações necessárias.  
- `window(int start_lin, int start_col, int end_lin, int end_col, const char* title, int frame_type)': Desenha uma janela na tela com as coordenadas inicial e final, o título central superior e o tipo de quadro especificado.  
- `label(int row, int column, const char text*)`: Exibe um rótulo no local especificado na tela.  

Ele também tem funções para ler dados fornecidos pelo usuário.   
- `read_string(int line, int column, int size, char* destination)': Lê uma string fornecida pelo usuário do local especificado na tela.  
- "read_integer(int line, int column, int size)": lê um  inteiro fornecido pelo usuário de um local especificado na tela.  
- `read_decimal(int row, int column, int length)': Lê um número decimal fornecido pelo usuário a partir da posição especificada na tela.  

Você pode usar esse recurso para criar interfaces de usuário baseadas em texto que podem interagir com os usuários lendo dados e apresentando informações de maneira organizada. É importante ressaltar que este código serve como um exemplo básico e pode ser adaptado às necessidades específicas de cada projeto. Além disso, dependendo dos recursos de limpeza de tela e posicionamento do cursor suportados pelo seu sistema, pode ser necessário adaptar certas partes do código para outros sistemas operacionais.
