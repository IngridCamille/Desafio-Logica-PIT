# 🦇 BATCOMPUTADOR: GIBIS

## 1. Sobre o projeto

O Batcomputador: Gibis é um sistema desenvolvido em Python com o objetivo de gerenciar uma coleção de histórias em quadrinhos (gibis).

O sistema permite cadastrar, visualizar, atualizar e remover gibis de um catálogo, facilitando a organização das informações.

O projeto foi desenvolvido para colocar em prática os conteúdos estudados na disciplina de Lógica, Algoritmos e Programação.

## 2. Tecnologias e conteúdos utilizados

Durante o desenvolvimento, utilizamos:

- **Python:** linguagem de programação utilizada no desenvolvimento do sistema.
- **Listas:** utilizadas para armazenar os gibis cadastrados.
- **Dicionários:** utilizados para organizar as informações de cada gibi.
- **Funções:** utilizadas para separar e organizar as operações do sistema.
- **Estruturas condicionais:** utilizadas para verificar as escolhas do usuário.
- **Estruturas de repetição:** utilizadas para manter o menu em funcionamento.
- **Bibliotecas `os` e `time`:** utilizadas para executar ações no terminal e controlar pausas.
- **Códigos ANSI:** utilizados para personalizar as cores e a aparência do terminal.

## 3. Funcionalidades do sistema — CRUD

O sistema possui quatro operações principais:

- **CREATE:** permite cadastrar novos gibis no catálogo.
- **READ:** permite visualizar os gibis cadastrados.
- **UPDATE:** permite atualizar as informações de um gibi.
- **DELETE:** permite remover gibis do catálogo.

## 4. Código-fonte completo

A seguir, apresentamos o código completo do arquivo `main.py`, responsável pelo funcionamento do Batcomputador: Gibis. Os comentários explicam as principais partes da implementação.

```python
# Importação das bibliotecas utilizadas no projeto
import os
import time

# Comando utilizado para habilitar o suporte a cores ANSI em determinados terminais Windows
os.system("")

# Variáveis que armazenam os códigos ANSI para personalizar a aparência do terminal
AMARELO = "\033[93m"
VERDE = "\033[92m"
VERMELHO = "\033[91m"
CIANO = "\033[96m"
NEGRITO = "\033[1m"
RESET = "\033[0m"

# Função responsável por limpar a tela do terminal
# Verifica o sistema operacional para utilizar o comando adequado
def limpar_tela():
    os.system("cls" if os.name == "nt" else "clear")

# Função responsável por exibir o banner do Batcomputador
def exibir_banner():
    print(f"""{AMARELO}{NEGRITO}
         _,    _   _    ,_
    .o888P     Y8o8Y     Y888o.
   d88888      88888      88888b
  d888888b_  _d88888b_  _d888888b
  8888888888888888888888888888888
  8888888888888888888888888888888
  YJGS8P"Y888P"Y888P"Y888P"Y8888P
   Y888   '8'   Y8P   '8'   888Y
    '8o          V          o8'
      `                     `
   === BATCOMPUTADOR: GIBIS ==={RESET}
""")

# ==================================================
# CREATE - ADICIONAR GIBI
# ==================================================

# Função responsável por cadastrar um novo gibi
# Recebe o catálogo como parâmetro para adicionar o novo registro
def adicionar_gibi(catalogo):
    print(f"\n{CIANO}--- ADICIONAR NOVO GIBI ---{RESET}")

    # Solicita as informações do gibi ao usuário
    # strip() remove espaços em branco do início e do final do texto
    titulo = input("Título do gibi: ").strip()
    autor = input("Roteirista/Autor: ").strip()
    ano = input("Ano de lançamento: ").strip()

    # Gera automaticamente o ID do novo gibi
    # Se a lista não estiver vazia, pega o ID do último registro e acrescenta 1
    # Se estiver vazia, começa pelo ID 1
    novo_id = catalogo[-1]["id"] + 1 if catalogo else 1

    # Organiza os dados do novo gibi em um dicionário
    novo_gibi = {
        "id": novo_id,
        "titulo": titulo,
        "autor": autor,
        "ano": ano
    }

    # Adiciona o dicionário ao final da lista
    catalogo.append(novo_gibi)

    # Exibe uma mensagem confirmando o cadastro
    print(f"\n{VERDE}[✔] '{titulo}' adicionado ao catálogo!{RESET}")

    # Aguarda 1,5 segundo antes de continuar
    time.sleep(1.5)


# ==================================================
# READ - LISTAR GIBIS
# ==================================================

# Função responsável por exibir todos os gibis cadastrados
def listar_gibis(catalogo):
    print(f"\n{CIANO}--- CATÁLOGO DA BATCAVERNA ---{RESET}")

    # Verifica se o catálogo está vazio
    # return encerra a função caso não existam registros
    if not catalogo:
        print(f"{VERMELHO}Nenhum gibi cadastrado no momento.{RESET}")
        return

    # Exibe os títulos das colunas com alinhamento
    print(f"{AMARELO}{'ID':<4} | {'TÍTULO':<28} | {'AUTOR':<18} | {'ANO':<6}{RESET}")
    print("-" * 64)

    # Percorre a lista e apresenta as informações de cada gibi
    for gibi in catalogo:
        print(f"{gibi['id']:<4} | {gibi['titulo']:<28} | {gibi['autor']:<18} | {gibi['ano']:<6}")


# ==================================================
# UPDATE - ATUALIZAR GIBI
# ==================================================

# Função responsável por atualizar as informações de um gibi
def atualizar_gibi(catalogo):

    # Primeiro, exibe os gibis disponíveis
    listar_gibis(catalogo)

    # Verifica se existem registros para atualizar
    if not catalogo:
        time.sleep(1.5)
        return

    # Tenta receber o ID como número inteiro
    # try e except evitam que o programa seja interrompido caso o usuário digite algo inválido
    try:
        id_busca = int(input("\nDigite o ID do gibi que deseja atualizar: "))
    except ValueError:
        print(f"{VERMELHO}[!] ID inválido. Digite apenas números.{RESET}")
        time.sleep(1.5)
        return

    # Percorre o catálogo procurando o gibi com o ID informado
    for gibi in catalogo:
        if gibi["id"] == id_busca:

            # Permite alterar as informações
            # Se o usuário pressionar Enter sem digitar nada, mantém o valor anterior
            print(f"\n{AMARELO}Editando '{gibi['titulo']}' (aperte Enter para manter o atual):{RESET}")

            gibi["titulo"] = input(f"Novo título [{gibi['titulo']}]: ").strip() or gibi["titulo"]
            gibi["autor"] = input(f"Novo autor [{gibi['autor']}]: ").strip() or gibi["autor"]
            gibi["ano"] = input(f"Novo ano [{gibi['ano']}]: ").strip() or gibi["ano"]

            # Confirma que o gibi foi atualizado
            print(f"\n{VERDE}[✔] Gibi atualizado com sucesso!{RESET}")
            time.sleep(1.5)
            return

    # Caso nenhum registro corresponda ao ID informado
    print(f"{VERMELHO}[!] Gibi com ID {id_busca} não encontrado.{RESET}")
    time.sleep(1.5)


# ==================================================
# DELETE - REMOVER GIBI
# ==================================================

# Função responsável por remover um gibi do catálogo
def remover_gibi(catalogo):

    # Exibe os gibis cadastrados antes da remoção
    listar_gibis(catalogo)

    # Verifica se existem registros para remover
    if not catalogo:
        time.sleep(1.5)
        return

    # Solicita o ID do gibi que será removido
    try:
        id_busca = int(input("\nDigite o ID do gibi que deseja remover: "))
    except ValueError:
        print(f"{VERMELHO}[!] ID inválido. Digite apenas números.{RESET}")
        time.sleep(1.5)
        return

    # Percorre a lista procurando o registro correspondente
    for gibi in catalogo:
        if gibi["id"] == id_busca:

            # Remove o dicionário correspondente da lista
            catalogo.remove(gibi)

            # Exibe uma mensagem de confirmação
            print(f"\n{VERDE}[✔] '{gibi['titulo']}' removido do catálogo!{RESET}")
            time.sleep(1.5)
            return

    # Caso o ID não seja encontrado
    print(f"{VERMELHO}[!] Gibi com ID {id_busca} não encontrado.{RESET}")
    time.sleep(1.5)


# ==================================================
# MENU PRINCIPAL
# ==================================================

# Função principal que organiza a execução do sistema
def main():

    # Cria a lista inicial com três gibis cadastrados
    # Cada gibi é representado por um dicionário
    catalogo = [
        {"id": 1, "titulo": "Batman: Ano Um", "autor": "Frank Miller", "ano": "1987"},
        {"id": 2, "titulo": "A Piada Mortal", "autor": "Alan Moore", "ano": "1988"},
        {"id": 3, "titulo": "O Cavaleiro das Trevas", "autor": "Frank Miller", "ano": "1986"},
    ]

    # Mantém o menu em execução até que o usuário escolha sair
    while True:

        # Limpa a tela e exibe o banner
        limpar_tela()
        exibir_banner()

        # Apresenta as opções disponíveis
        print(f"{NEGRITO}Escolha uma opção:{RESET}")
        print(f"{AMARELO}[1]{RESET} Cadastrar novo gibi")
        print(f"{AMARELO}[2]{RESET} Listar catálogo")
        print(f"{AMARELO}[3]{RESET} Atualizar gibi")
        print(f"{AMARELO}[4]{RESET} Remover gibi")
        print(f"{AMARELO}[0]{RESET} Desligar Batcomputador")

        # Recebe a opção escolhida pelo usuário
        opcao = input(f"\n{CIANO}>>> {RESET}").strip()

        # Verifica a opção escolhida e chama a função correspondente
        if opcao == "1":
            adicionar_gibi(catalogo)

        elif opcao == "2":
            listar_gibis(catalogo)
            input(f"\n{AMARELO}Pressione Enter para voltar ao menu...{RESET}")

        elif opcao == "3":
            atualizar_gibi(catalogo)

        elif opcao == "4":
            remover_gibi(catalogo)

        # Encerra o sistema quando o usuário escolhe 0
        elif opcao == "0":
            print(f"\n{AMARELO}Encerrando o Batcomputador... Até logo, Cavaleiro das Trevas!{RESET}")
            time.sleep(1.2)
            break

        # Trata opções que não existem no menu
        else:
            print(f"\n{VERMELHO}[!] Opção inválida! Tente novamente.{RESET}")
            time.sleep(1.2)


# Verifica se o arquivo está sendo executado diretamente
# Caso esteja, chama a função principal
if __name__ == "__main__":
    main()
```

## 5. Dificuldades encontradas

Durante o desenvolvimento do projeto, encontramos algumas dificuldades, principalmente na utilização de listas e dicionários, na geração automática dos IDs e na organização das funções responsáveis pelas operações CRUD. Também precisamos compreender como as funções acessam e modificam o catálogo e como as estruturas condicionais e de repetição controlam o funcionamento do menu.

## 6. Utilização da Inteligência Artificial

Durante o desenvolvimento, utilizamos o ChatGPT como ferramenta de apoio ao aprendizado e à programação. Ele nos auxiliou na compreensão de conceitos de Python, na explicação de trechos do código, na organização das funções e na identificação de possíveis erros. A inteligência artificial foi utilizada como suporte, enquanto estudávamos e compreendíamos as estruturas implementadas para conseguir explicar o funcionamento do sistema.

## 7. Melhorias futuras

Como possibilidades de melhorias futuras, pretendemos implementar o armazenamento permanente dos dados em arquivos, desenvolver uma interface gráfica para facilitar a interação com o usuário, adicionar funcionalidades de pesquisa e organização dos gibis e aprimorar a validação das informações cadastradas.

## 8. Considerações finais

O desenvolvimento do Batcomputador: Gibis possibilitou colocar em prática os conhecimentos adquiridos na disciplina de Lógica, Algoritmos e Programação. Por meio do projeto, trabalhamos com listas, dicionários, funções, estruturas condicionais, estruturas de repetição e operações CRUD, contribuindo para o desenvolvimento do nosso raciocínio lógico e da organização do código.

## 9. Apresentação do projeto

Além do código-fonte, desenvolvemos uma apresentação interativa em HTML para demonstrar o funcionamento do Batcomputador: Gibis.

A apresentação está organizada por etapas, mostrando a proposta do projeto, as operações CRUD, a explicação de cada funcionalidade e o código utilizado.

**Acesse nossa apresentação:** [[[BATCOMPUTADOR: GIBIS — Apresentação](./apresentacao.html](https://github.com/IngridCamille/Desafio-Logica-PIT/blob/4f0fe4c836796c4cd2bc501392424e6b2557d95d/BATCOMPUTADOR_%20GIBIS%20%E2%80%94%20Roteiro%20de%20apresenta%C3%A7%C3%A3o.html))]](https://github.com/IngridCamille/Desafio-Logica-PIT/blob/4f0fe4c836796c4cd2bc501392424e6b2557d95d/BATCOMPUTADOR_%20GIBIS%20%E2%80%94%20Roteiro%20de%20apresenta%C3%A7%C3%A3o.html)

---

**Arquivo principal:** `main.py`

**Arquivo da apresentação:** `apresentacao.html`

O código completo do sistema está apresentado neste README e também organizado no arquivo principal do projeto.
