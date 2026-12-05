ALGORITMO ConcluirTarefa

INÍCIO

    ESCREVER "Digite o nome da tarefa:"
    LER nomeTarefa

    encontrada <- FALSO

    PARA CADA tarefa NA listaDeTarefas FAZER

        SE tarefa.nome = nomeTarefa ENTÃO
            tarefa.estado <- "Concluída"
            encontrada <- VERDADEIRO
            ESCREVER "Tarefa concluída com sucesso!"
        FIM SE

    FIM PARA

    SE encontrada = FALSO ENTÃO
        ESCREVER "Tarefa não encontrada."
    FIM SE

FIM
