# -atividade-logica-algoritmos-matheus-silva-souza-azevedo








ALGORITMO ControleAcesso

VARIAVEIS
    lista_alunos: conjunto de strings
    aluno_atual: string
    fila_alunos: lista de strings
    contador: inteiro

INICIO
    // Inicialização da lista oficial de alunos
    lista_alunos <- {"Ana", "Bruno", "Carla", "Diego", "Fernanda"}
    
    // Fila de alunos aguardando entrada
    fila_alunos <- {"Ana", "Carlos", "Fernanda", "João"}
    
    contador <- 0
    
    ENQUANTO contador < tamanho(fila_alunos) FAÇA
        aluno_atual <- fila_alunos[contador]
        
        SE aluno_atual ESTIVER NA lista_alunos ENTÃO
            ESCREVA("Entrada permitida para: ", aluno_atual)
        SENÃO
            ESCREVA("ERRO: ", aluno_atual, " não consta na lista oficial. Acesso negado.")
        FIM_SE
        
        contador <- contador + 1
    FIM_ENQUANTO
    
    ESCREVA("Processamento da fila concluído.")
FIM
