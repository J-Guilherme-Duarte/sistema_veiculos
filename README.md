![Python](https://img.shields.io/badge/Python-3-blue)
![GUI](https://img.shields.io/badge/Interface-Tkinter-green)
![POO](https://img.shields.io/badge/POO-Project-red)
![Persistência](https://img.shields.io/badge/Dados-CSV-orange)
![Status](https://img.shields.io/badge/status-concluded-brightgreen)

# Expresso Central — Sistema de Gerenciamento de Tráfego Escolar

Projeto final da disciplina de **Programação Orientada a Objetos (POO)** no **IFRN**.

O **Expresso Central** é um sistema desktop com interface gráfica desenvolvido em Python para administrar uma frota de transporte escolar (ônibus, vans, micro-ônibus e bicicletas), controlando usuários, motoristas, lotação, pontos de parada, avisos e notificações, com persistência de dados em arquivos **CSV**.

## Funcionalidades

### Perfil Gerenciador (Admin)
- **Dashboard:** Resumo quantitativo em tempo real da frota (ônibus, vans, micro-ônibus e bicicletas).
- **Controle de Frota Pesada:** Visualização da frota em tabela e controle de entrada/saída de passageiros respeitando a capacidade máxima de cada veículo.
- **Gestão de Bicicletas:** Cadastro de novas unidades e controle de empréstimo e devolução.
- **Cadastros:** Cadastro de veículos (com validação de motorista existente), alteração de motorista vinculado, cadastro de novos motoristas e cadastro de pontos de parada.
- **Pontos de Parada:** Adição, edição e exclusão de pontos e tipos de veículos autorizados.
- **Comunicação:** Publicação e exclusão de avisos no mural, além de visualização e gerenciamento de notificações enviadas pelos usuários.

### Perfil Usuário (Comum)
- **Mural de Avisos:** Consulta aos informativos publicados pela gerência.
- **Pontos de Parada:** Visualização dos endereços e veículos autorizados.
- **Notificar Gerência:** Envio de mensagens e ocorrências com registro automático de data.

### Autenticação
- Login e cadastro de contas com separação de acesso por perfil (`Usuário` / `Gerenciador`).

## Requisitos

- **Python 3.x** (nenhuma biblioteca externa é necessária; o projeto utiliza apenas módulos nativos: `tkinter`, `abc`, `csv` e `datetime`).

## Estrutura do Projeto

```text
sistema_veiculos/
├── dados.py         # Mixins e operador para leitura/escrita em arquivos CSV
├── interface.py     # Interface gráfica (Tkinter) e ponto de entrada da aplicação
├── main.py          # Regras de negócio (Gerenciador, FrotaVeiculos, Ponto_parada, Aviso)
├── pessoas.py       # Hierarquia de usuários (Pessoa, Motorista, Passageiro, Pessoa_admin)
├── veiculos.py      # Hierarquia da frota (Veiculo, Onibus, Van, Micro_onibus, Bicicleta)
└── README.md
```

> Os arquivos CSV (`usuarios.csv`, `veiculos.csv`, `bicicletas.csv`, `pontos_parada.csv`, `avisos.csv` e `notificacoes.csv`) são lidos e gerados automaticamente na execução do sistema.

## Como Executar o Projeto

1. Clone o repositório:
```bash
git clone https://github.com/J-Guilherme-Duarte/sistema_veiculos.git
```

2. Acesse a pasta do projeto:
```bash
cd sistema_veiculos
```

3. Execute a interface gráfica:
```bash
python interface.py
```

## Conceitos Aplicados

- **Programação Orientada a Objetos:** Classes abstratas (`abc.ABC`), herança, encapsulamento (`__atributos` e `@property`), polimorfismo e *mixins*.
- **Interface Gráfica (GUI):** Construção de janelas, abas (`ttk.Notebook`), tabelas (`ttk.Treeview`) e modais com `tkinter`.
- **Modularização:** Separação clara entre dados, modelos, regras de negócio e interface.
- **Persistência em CSV:** Leitura e gravação com `csv.DictReader` e `csv.DictWriter`.

## Equipe

- **Professor:** Demetrios Araujo Magalhaes Coutinho
- [José Guilherme Duarte da Silva](https://github.com/J-Guilherme-Duarte)
- [João Gabriel Sarmento Fernandes](https://github.com/joaog139)
- [Carlos Eduardo da Silva Costa](https://github.com/Carlos1630)
- [Vitor Eleotério Gomes Melquiades Silva](https://github.com/V-Eleoterio)

---

> Todos os direitos sobre o código presente neste repositório pertencem aos integrantes do grupo.
