
import java.util.*;

public class Bingo {

    private static final Scanner scanner = new Scanner(System.in);
    private static final Random random = new Random();
    private static final int TAMANHO = 5;
    private static final int LIMITE = 75;

    static class Jogador {

        private final String nome;
        private final int[][] cartela = new int[TAMANHO][TAMANHO];
        private final boolean[][] marcados = new boolean[TAMANHO][TAMANHO];

        public Jogador(String nome) {
            this.nome = nome;
            gerarCartela();
        }

        private void gerarCartela() {
            for (int coluna = 0; coluna < TAMANHO; coluna++) {
                List<Integer> numeros = new ArrayList<>();

                int inicio = coluna * 15 + 1;

                for (int i = inicio; i < inicio + 15; i++) {
                    numeros.add(i);
                }

                Collections.shuffle(numeros, random);

                for (int linha = 0; linha < TAMANHO; linha++) {
                    cartela[linha][coluna] = numeros.get(linha);
                }
            }

            cartela[2][2] = 0;
            marcados[2][2] = true;
        }

        public void marcarNumero(int numero) {
            for (int linha = 0; linha < TAMANHO; linha++) {
                for (int coluna = 0; coluna < TAMANHO; coluna++) {
                    if (cartela[linha][coluna] == numero) {
                        marcados[linha][coluna] = true;
                    }
                }
            }
        }

        public boolean verificarBingo() {
            for (int i = 0; i < TAMANHO; i++) {
                boolean linha = true;
                boolean coluna = true;

                for (int j = 0; j < TAMANHO; j++) {
                    linha &= marcados[i][j];
                    coluna &= marcados[j][i];
                }

                if (linha || coluna) {
                    return true;
                }
            }

            boolean diagonalPrincipal = true;
            boolean diagonalSecundaria = true;

            for (int i = 0; i < TAMANHO; i++) {
                diagonalPrincipal &= marcados[i][i];
                diagonalSecundaria &= marcados[i][TAMANHO - 1 - i];
            }

            return diagonalPrincipal || diagonalSecundaria;
        }

        public void exibirCartela() {
            System.out.println("\nJogador: " + nome);
            System.out.println("  B     I     N     G     O");
            System.out.println("+-----+-----+-----+-----+-----+");

            for (int linha = 0; linha < TAMANHO; linha++) {
                for (int coluna = 0; coluna < TAMANHO; coluna++) {

                    if (cartela[linha][coluna] == 0) {
                        System.out.print("|FREE ");
                    } else if (marcados[linha][coluna]) {
                        System.out.printf("|[%02d] ", cartela[linha][coluna]);
                    } else {
                        System.out.printf("| %02d  ", cartela[linha][coluna]);
                    }
                }

                System.out.println("|");
                System.out.println("+-----+-----+-----+-----+-----+");
            }
        }

        public String getNome() {
            return nome;
        }
    }

    public static void main(String[] args) {
        int opcao;

        do {
            System.out.println("\n========== BINGO ==========");
            System.out.println("1 - Nova partida");
            System.out.println("2 - Regras do jogo");
            System.out.println("0 - Sair");
            System.out.println("===========================");

            opcao = lerInteiro("Escolha uma opção: ", 0, 2);

            switch (opcao) {
                case 1 -> iniciarPartida();
                case 2 -> exibirRegras();
                case 0 -> System.out.println("Jogo encerrado.");
            }

        } while (opcao != 0);

        scanner.close();
    }

    private static void iniciarPartida() {
        List<Jogador> jogadores = new ArrayList<>();
        List<Integer> numerosDisponiveis = new ArrayList<>();
        List<Integer> historico = new ArrayList<>();

        int quantidade = lerInteiro(
                "Quantidade de jogadores: ", 1, 10
        );

        for (int i = 1; i <= quantidade; i++) {
            String nome;

            do {
                System.out.print("Nome do jogador " + i + ": ");
                nome = scanner.nextLine().trim();
            } while (nome.isBlank());

            jogadores.add(new Jogador(nome));
        }

        for (int i = 1; i <= LIMITE; i++) {
            numerosDisponiveis.add(i);
        }

        Collections.shuffle(numerosDisponiveis, random);

        jogadores.forEach(Jogador::exibirCartela);

        while (!numerosDisponiveis.isEmpty()) {
            System.out.println("\n1 - Sortear número");
            System.out.println("2 - Exibir cartelas");
            System.out.println("3 - Histórico de sorteios");
            System.out.println("0 - Encerrar partida");

            int opcao = lerInteiro("Escolha: ", 0, 3);

            switch (opcao) {
                case 0 -> {
                    System.out.println("Partida encerrada.");
                    return;
                }

                case 1 -> {
                    int numero = numerosDisponiveis.remove(
                            numerosDisponiveis.size() - 1
                    );

                    historico.add(numero);

                    System.out.println("\nNúmero sorteado: "
                            + identificarLetra(numero) + "-" + numero);

                    List<Jogador> vencedores = new ArrayList<>();

                    for (Jogador jogador : jogadores) {
                        jogador.marcarNumero(numero);

                        if (jogador.verificarBingo()) {
                            vencedores.add(jogador);
                        }
                    }

                    jogadores.forEach(Jogador::exibirCartela);

                    System.out.println("Números sorteados: "
                            + historico.size() + "/" + LIMITE);

                    if (!vencedores.isEmpty()) {
                        exibirVencedores(vencedores, historico);
                        return;
                    }
                }

                case 2 -> jogadores.forEach(Jogador::exibirCartela);

                case 3 -> {
                    System.out.println("\nHistórico: " + historico);
                    System.out.println("Total: " + historico.size());
                }
            }
        }
    }

    private static String identificarLetra(int numero) {
        if (numero <= 15) return "B";
        if (numero <= 30) return "I";
        if (numero <= 45) return "N";
        if (numero <= 60) return "G";
        return "O";
    }

    private static void exibirVencedores(
            List<Jogador> vencedores,
            List<Integer> historico
    ) {
        System.out.println("\n===========================");
        System.out.println("           BINGO!");
        System.out.println("===========================");

        if (vencedores.size() > 1) {
            System.out.println("Empate entre os jogadores:");
        } else {
            System.out.println("Vencedor da partida:");
        }

        for (Jogador jogador : vencedores) {
            System.out.println(jogador.getNome());
            jogador.exibirCartela();
        }

        System.out.println("\nTotal de rodadas: " + historico.size());
        System.out.println("Histórico: " + historico);
        System.out.println("Fim da partida.");
    }

    private static int lerInteiro(String mensagem, int minimo, int maximo) {
        while (true) {
            System.out.print(mensagem);

            try {
                int valor = Integer.parseInt(scanner.nextLine().trim());

                if (valor >= minimo && valor <= maximo) {
                    return valor;
                }
            } catch (NumberFormatException ignored) {
            }

            System.out.println("Informe um número entre "
                    + minimo + " e " + maximo + ".");
        }
    }

    private static void exibirRegras() {
        System.out.println("\n========== REGRAS ==========");
        System.out.println("Cada jogador recebe uma cartela 5x5.");
        System.out.println("Os números variam de 1 a 75.");
        System.out.println("O centro da cartela é livre.");
        System.out.println("Os números são sorteados sem repetição.");
        System.out.println("As marcações são automáticas.");
        System.out.println("Vence quem completar uma linha,");
        System.out.println("coluna ou diagonal.");
        System.out.println("Empates são permitidos.");
        System.out.println("============================");
    }
}
