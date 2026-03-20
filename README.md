# Exercícios – Redes, Sistemas Operacionais e Programação Concorrente

Repositório com exercícios e projetos desenvolvidos nas disciplinas de **Redes de Computadores**, **Sistemas Operacionais** e **Programação Concorrente**.

---

## Estrutura do Repositório

```
.
├── redes-scan-main/          # Redes – Scanner ARP com Scapy
├── SO-Cliente-Servidor-main/ # Sistemas Operacionais – Cliente/Servidor com Sockets
├── Semafaro-main/            # Programação Concorrente – Semáforo (Simulação de Banco)
└── Projeto-Concorrente-main/ # Programação Concorrente – QuickSort Paralelo (OpenMP e MPI)
```

---

## 1. Redes – Scanner ARP (`redes-scan-main`)

**Disciplina:** Redes de Computadores  
**Linguagem:** Python  
**Biblioteca:** [Scapy](https://scapy.net/)

### Descrição

Script que realiza um scan periódico de uma sub-rede utilizando requisições ARP. A cada segundo, envia pacotes ARP broadcast para a sub-rede configurada e lista os dispositivos que respondem, exibindo seus endereços IP e MAC.

### Como executar

```bash
cd redes-scan-main
# Instale a dependência
pip install scapy

# Execute (requer privilégios de administrador/root)
# O arquivo do script chama-se "scapy" (sem extensão .py)
sudo python3 scapy
```

> **Atenção:** altere a variável `subnet` no script para a sub-rede desejada (padrão: `10.0.84.0/24`).  
> Pressione **ENTER** ou **Ctrl+C** para interromper o scan.

---

## 2. Sistemas Operacionais – Cliente/Servidor com Sockets (`SO-Cliente-Servidor-main`)

**Disciplina:** Sistemas Operacionais  
**Linguagem:** Python  
**Biblioteca:** `socket`, `threading`, `datetime`

### Descrição

Implementação de um servidor multithreaded e um cliente que se comunicam via TCP/IP. O cliente envia comandos ao servidor solicitando data, hora ou ambos, e o servidor responde com a informação atual.

| Comando | Resposta do servidor         |
|---------|------------------------------|
| `d`     | Data atual (`DD/MM/YYYY`)    |
| `h`     | Hora atual (`HH:MM:SS`)      |
| `dh`    | Data e hora (`DD/MM/YYYY HH:MM:SS`) |
| `sair`  | Encerra a conexão            |

### Como executar

```bash
cd SO-Cliente-Servidor-main

# Em um terminal, inicie o servidor
python Servidor.py

# Em outro terminal, inicie o cliente
python Cliente.py
```

> O servidor escuta em `127.3.2.1:8080` e suporta múltiplos clientes simultâneos via threads.

---

## 3. Programação Concorrente – Semáforo (`Semafaro-main`)

**Disciplina:** Programação Concorrente / Sistemas Operacionais  
**Linguagem:** Python  
**Biblioteca:** `threading`, `time`, `random`

### Descrição

Simulação de atendimento em um banco com 3 caixas e 30 clientes. Utiliza **semáforos** (`threading.Semaphore`) para controlar o acesso às caixas, garantindo que no máximo 3 clientes sejam atendidos ao mesmo tempo.

- Clientes chegam à fila em intervalos aleatórios.
- Cada caixa atende um cliente por vez, em tempo aleatório (3–10 s).
- O programa encerra quando todos os 30 clientes forem atendidos.

### Como executar

```bash
cd Semafaro-main
python Banco.py
```

---

## 4. Programação Concorrente – QuickSort Paralelo (`Projeto-Concorrente-main`)

**Disciplina:** Programação Concorrente  
**Linguagem:** C  
**Bibliotecas:** OpenMP (`main.c`) e MPI (`teste.c`)

### Descrição

Dois programas em C que implementam o algoritmo **QuickSort** de forma paralela, comparando o desempenho com a versão sequencial:

- **`Algordenacao/main.c` (OpenMP):** paraleliza as chamadas recursivas do QuickSort usando tarefas OpenMP (`#pragma omp task`). Ordena 1.000.000 elementos e exibe os tempos sequencial e paralelo.
- **`teste.c` (MPI):** distribui partes do vetor entre processos MPI (`MPI_Scatter`), cada processo ordena sua parte localmente, e os resultados são reunidos no processo 0 (`MPI_Gather`).

### Como compilar e executar

**OpenMP:**
```bash
cd Projeto-Concorrente-main/Projeto-Concorrente-main/Algordenacao
gcc -fopenmp -o quicksort_omp main.c
./quicksort_omp
```

**MPI:**
```bash
cd Projeto-Concorrente-main/Projeto-Concorrente-main
mpicc -o quicksort_mpi teste.c
mpirun -np 4 ./quicksort_mpi
```

---

## Tecnologias Utilizadas

| Tecnologia | Projeto                       |
|------------|-------------------------------|
| Python / Scapy | Scanner ARP (Redes)       |
| Python / Sockets + Threads | Cliente-Servidor (SO) |
| Python / Semaphore | Simulação de Banco (Conc.) |
| C / OpenMP | QuickSort Paralelo (Conc.)    |
| C / MPI    | QuickSort Distribuído (Conc.) |

---

## Autor

**Valney Maia**  
Disciplinas: Redes de Computadores · Sistemas Operacionais · Programação Concorrente
