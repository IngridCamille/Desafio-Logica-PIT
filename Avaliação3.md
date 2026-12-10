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
import os
import time
import json

# pra colocar cor
os.system("")

# arquivo onde os gibis ficarão salvos
ARQUIVO_JSON = "catalogo.json"

# escolha de cores pra ficar mais bonitin
AMARELO = "\033[93m"
VERDE = "\033[92m"
VERMELHO = "\033[91m"
CIANO = "\033[96m"
NEGRITO = "\033[1m"
RESET = "\033[0m"


def salvar_catalogo(catalogo):
    with open(ARQUIVO_JSON, "w", encoding="utf-8") as arquivo:
        json.dump(catalogo, arquivo, ensure_ascii=False, indent=4)


def carregar_catalogo():
    if os.path.exists(ARQUIVO_JSON):
        try:
            with open(ARQUIVO_JSON, "r", encoding="utf-8") as arquivo:
                return json.load(arquivo)
        except json.JSONDecodeError:
            print(f"{VERMELHO}[!] Arquivo JSON inválido. Carregando catálogo inicial.{RESET}")

    return [
        {"id": 1, "titulo": "Batman: Ano Um", "autor": "Frank Miller", "ano": "1987"},
        {"id": 2, "titulo": "A Piada Mortal", "autor": "Alan Moore", "ano": "1988"},
        {"id": 3, "titulo": "O Cavaleiro das Trevas", "autor": "Frank Miller", "ano": "1986"},
    ]


#pra não ficar voltando
def limpar_tela():
    os.system("cls" if os.name == "nt" else "clear")


#símbolo do BATMAAAAAAN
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


# CREATE de Adicionar gibi
def adicionar_gibi(catalogo):
    print(f"\n{CIANO}--- ADICIONAR NOVO GIBI ---{RESET}")
    titulo = input("Título do gibi: ").strip()
    autor = input("Roteirista/Autor: ").strip()
    ano = input("Ano de lançamento: ").strip()

    # gera um ID maior que todos os IDs atualmente cadastrados
    novo_id = max((gibi["id"] for gibi in catalogo), default=0) + 1

    novo_gibi = {
        "id": novo_id,
        "titulo": titulo,
        "autor": autor,
        "ano": ano
    }

    catalogo.append(novo_gibi)
    salvar_catalogo(catalogo)
    print(f"\n{VERDE}[✔] '{titulo}' adicionado ao catálogo!{RESET}")
    time.sleep(1.5)


# READ mostrar todos os gibis
def listar_gibis(catalogo):
    print(f"\n{CIANO}--- CATÁLOGO DA BATCAVERNA ---{RESET}")
    if not catalogo:
        print(f"{VERMELHO}Nenhum gibi cadastrado no momento.{RESET}")
        return

    print(f"{AMARELO}{'ID':<4} | {'TÍTULO':<28} | {'AUTOR':<18} | {'ANO':<6}{RESET}")
    print("-" * 64)
    for gibi in catalogo:
        print(f"{gibi['id']:<4} | {gibi['titulo']:<28} | {gibi['autor']:<18} | {gibi['ano']:<6}")


# UPDATE (pra atualizar)
def atualizar_gibi(catalogo):
    listar_gibis(catalogo)
    if not catalogo:
        time.sleep(1.5)
        return

    try:
        id_busca = int(input("\nDigite o ID do gibi que deseja atualizar: "))
    except ValueError:
        print(f"{VERMELHO}[!] ID inválido. Digite apenas números.{RESET}")
        time.sleep(1.5)
        return

    for gibi in catalogo:
        if gibi["id"] == id_busca:
            print(f"\n{AMARELO}Editando '{gibi['titulo']}' (aperte Enter para manter o atual):{RESET}")
            gibi["titulo"] = input(f"Novo título [{gibi['titulo']}]: ").strip() or gibi["titulo"]
            gibi["autor"] = input(f"Novo autor [{gibi['autor']}]: ").strip() or gibi["autor"]
            gibi["ano"] = input(f"Novo ano [{gibi['ano']}]: ").strip() or gibi["ano"]

            salvar_catalogo(catalogo)
            print(f"\n{VERDE}[✔] Gibi atualizado com sucesso!{RESET}")
            time.sleep(1.5)
            return

    print(f"{VERMELHO}[!] Gibi com ID {id_busca} não encontrado.{RESET}")
    time.sleep(1.5)


# DELETE removendo gibi
def remover_gibi(catalogo):
    listar_gibis(catalogo)
    if not catalogo:
        time.sleep(1.5)
        return

    try:
        id_busca = int(input("\nDigite o ID do gibi que deseja remover: "))
    except ValueError:
        print(f"{VERMELHO}[!] ID inválido. Digite apenas números.{RESET}")
        time.sleep(1.5)
        return

    for gibi in catalogo:
        if gibi["id"] == id_busca:
            catalogo.remove(gibi)
            salvar_catalogo(catalogo)
            print(f"\n{VERDE}[✔] '{gibi['titulo']}' removido do catálogo!{RESET}")
            time.sleep(1.5)
            return

    print(f"{VERMELHO}[!] Gibi com ID {id_busca} não encontrado.{RESET}")
    time.sleep(1.5)


# menu
def main():
    catalogo = carregar_catalogo()

    # cria o arquivo JSON na primeira execução
    if not os.path.exists(ARQUIVO_JSON):
        salvar_catalogo(catalogo)

    while True:
        limpar_tela()
        exibir_banner()
        print(f"{NEGRITO}Escolha uma opção:{RESET}")
        print(f"{AMARELO}[1]{RESET} Cadastrar novo gibi")
        print(f"{AMARELO}[2]{RESET} Listar catálogo")
        print(f"{AMARELO}[3]{RESET} Atualizar gibi")
        print(f"{AMARELO}[4]{RESET} Remover gibi")
        print(f"{AMARELO}[0]{RESET} Desligar Batcomputador")

        opcao = input(f"\n{CIANO}>>> {RESET}").strip()

        if opcao == "1":
            adicionar_gibi(catalogo)
        elif opcao == "2":
            listar_gibis(catalogo)
            input(f"\n{AMARELO}Pressione Enter para voltar ao menu...{RESET}")
        elif opcao == "3":
            atualizar_gibi(catalogo)
        elif opcao == "4":
            remover_gibi(catalogo)
        elif opcao == "0":
            print(f"\n{AMARELO}Encerrando o Batcomputador... Até logo, Cavaleiro das Trevas!{RESET}")
            time.sleep(1.2)
            break
        else:
            print(f"\n{VERMELHO}[!] Opção inválida! Tente novamente.{RESET}")
            time.sleep(1.2)


#pra não dar erro no módulo
if __name__ == "__main__":
    main()

```

## 5. Dificuldades encontradas

Durante o desenvolvimento do projeto, encontramos algumas dificuldades, principalmente na utilização de listas e dicionários, na geração automática dos IDs e na organização das funções responsáveis pelas operações CRUD. Também precisamos compreender como as funções acessam e modificam o catálogo e como as estruturas condicionais e de repetição controlam o funcionamento do menu.

## 6. Utilização da Inteligência Artificial

Durante o desenvolvimento do projeto, utilizamos ferramentas de inteligência artificial como apoio em algumas etapas:

* Claude: utilizado como auxílio na produção e estruturação do HTML do projeto.
* ChatGPT: utilizado como apoio na análise, revisão e melhoria de alguns pontos do código Python, incluindo correções e ajustes na lógica e no armazenamento dos dados.

As ferramentas foram utilizadas como suporte ao desenvolvimento, enquanto a equipe participou da construção, análise e compreensão do projeto.

## 7. Melhorias futuras

Como possibilidades de melhorias futuras, pretendemos implementar o armazenamento permanente dos dados em arquivos, desenvolver uma interface gráfica para facilitar a interação com o usuário, adicionar funcionalidades de pesquisa e organização dos gibis e aprimorar a validação das informações cadastradas.

## 8. Considerações finais

O desenvolvimento do Batcomputador: Gibis possibilitou colocar em prática os conhecimentos adquiridos na disciplina de Lógica, Algoritmos e Programação. Por meio do projeto, trabalhamos com listas, dicionários, funções, estruturas condicionais, estruturas de repetição e operações CRUD, contribuindo para o desenvolvimento do nosso raciocínio lógico e da organização do código.

## 9. Apresentação do projeto

Além do código-fonte, desenvolvemos uma apresentação interativa em HTML para demonstrar o funcionamento do Batcomputador: Gibis.

A apresentação está organizada por etapas, mostrando a proposta do projeto, as operações CRUD, a explicação de cada funcionalidade e o código utilizado.

---

**Arquivo principal: https://github.com/IngridCamille/Desafio-Logica-PIT/blob/1371e2c7884ae983324387a6322c4eb6e53cc49a/Avalia%C3%A7%C3%A3opython.py**

**Site de Apoio a compreensão visual do Projeto: https://auralynstudies.neocities.org/**

**Site do Roteiro de apresentação: https://auralynstudies.neocities.org/apresentacao**

O código completo do sistema está apresentado neste README e também organizado no arquivo principal do projeto.
