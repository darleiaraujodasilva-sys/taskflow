ALGORITMO AdicionarTarefa

INÍCIO

    ESCREVER "Digite o nome da tarefa:"
    LER nomeTarefa

    SE nomeTarefa estiver vazio ENTÃO

        ESCREVER "Erro: o nome da tarefa é obrigatório."

    SENÃO

        tarefa.nome <- nomeTarefa

        tarefa.estado <- "Pendente"

        ADICIONAR tarefa À listaDeTarefas

        ESCREVER "Tarefa adicionada com sucesso!"

    FIM SE

FIM
