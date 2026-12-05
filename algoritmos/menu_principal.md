ALGORITMO MenuPrincipal

INÍCIO

    REPETIR

        ESCREVER "===== TASKFLOW ====="
        ESCREVER "1 - Adicionar tarefa"
        ESCREVER "2 - Concluir tarefa"
        ESCREVER "0 - Sair"

        LER opcao

        SE opcao = 1 ENTÃO
            EXECUTAR AdicionarTarefa

        SENÃO SE opcao = 2 ENTÃO
            EXECUTAR ConcluirTarefa

        SENÃO SE opcao = 0 ENTÃO
            ESCREVER "A sair do TaskFlow"

        SENÃO
            ESCREVER "Opção inválida"

        FIM SE

    ATÉ opcao = 0

FIM
