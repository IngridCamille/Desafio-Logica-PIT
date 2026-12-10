# 🦇 BATCOMPUTADOR: GIBIS

## 1. Sobre o projeto

O Batcomputador: Gibis é um sistema de gerenciamento de um catálogo de histórias em quadrinhos do Batman, desenvolvido em Python como projeto acadêmico.

O objetivo é permitir que o usuário cadastre, consulte, atualize e remova gibis de maneira simples e organizada, utilizando as operações CRUD.

## 2 Objetivos

* Desenvolver um sistema funcional de gerenciamento de gibis.
* Aplicar os conceitos de lógica de programação e Python.
* Trabalhar com listas, dicionários, funções e estruturas condicionais.
* Implementar o armazenamento de dados em arquivos JSON.
* Praticar o trabalho em equipe e a organização de um projeto de programação.


## 3. O sistema utiliza as quatro operações do CRUD:

Operação	Função	Descrição
- Create	adicionar_gibi() Cadastra novos gibis no catálogo.
- Read	listar_gibis() Exibe os gibis cadastrados.
- Update	atualizar_gibi() Permite atualizar informações dos gibis.
- Delete	remover_gibi() Remove gibis do catálogo.

## 4. Armazenamento de dados

Inicialmente, os dados são organizados utilizando listas e dicionários em Python.

Para melhorar o funcionamento do sistema, implementamos o armazenamento externo em um arquivo JSON (catalogo.json).

Com essa implementação:

* Os gibis cadastrados ficam salvos no arquivo.
* As alterações realizadas são armazenadas automaticamente.
* Os dados permanecem disponíveis mesmo após fechar o programa.
* O catálogo é carregado automaticamente quando o sistema é iniciado.

Também corrigimos a geração dos IDs para evitar repetições entre os gibis que estão cadastrados.

## 5. 🛠️ Tecnologias utilizadas

* Python: linguagem utilizada no desenvolvimento da lógica e das funcionalidades do sistema.
* JSON: formato utilizado para armazenar os dados externamente.
* HTML: utilizado na produção da interface do projeto.
* Visual Studio Code: ambiente utilizado para escrever e executar o código.
* GitHub: plataforma utilizada para armazenar e compartilhar o projeto.
  

## 6 Projeto completo abaixo:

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

## 7. Dificuldades encontradas

Durante o desenvolvimento do projeto, encontramos algumas dificuldades, principalmente na utilização de listas e dicionários, na geração automática dos IDs e na organização das funções responsáveis pelas operações CRUD. Também precisamos compreender como as funções acessam e modificam o catálogo e como as estruturas condicionais e de repetição controlam o funcionamento do menu.

## 8. Utilização da Inteligência Artificial

Durante o desenvolvimento do projeto, utilizamos ferramentas de inteligência artificial como apoio em algumas etapas:

* Claude: utilizado como auxílio na produção e estruturação do HTML do projeto.
* ChatGPT: utilizado como apoio na análise, revisão e melhoria de alguns pontos do código Python, incluindo correções e ajustes na lógica e no armazenamento dos dados.

As ferramentas foram utilizadas como suporte ao desenvolvimento, enquanto a equipe participou da construção, análise e compreensão do projeto.

## 9 Tecnologias utilizadas

* Python: linguagem utilizada no desenvolvimento da lógica e das funcionalidades do sistema.
* JSON: formato utilizado para armazenar os dados externamente.
* HTML: utilizado na produção da interface do projeto.
* Visual Studio Code: ambiente utilizado para escrever e executar o código.
* GitHub: plataforma utilizada para armazenar e compartilhar o projeto.

## 9. Integrantes e divisão das atividades

O desenvolvimento foi dividido entre os integrantes, de acordo com as operações do CRUD:

- Integrante	Responsabilidade
- Ingrid	Create – Cadastro de gibis
- Marina	Read – Consulta e listagem dos gibis
- Kaillany	Update – Atualização dos dados
- Alessandra	Delete – Remoção de gibis

Também corrigimos a geração dos IDs para evitar repetições entre os gibis que estão cadastrados.

## 11. Apresentação do projeto

Além do código-fonte, desenvolvemos uma apresentação interativa em HTML para demonstrar o funcionamento do Batcomputador: Gibis.

A apresentação está organizada por etapas, mostrando a proposta do projeto, as operações CRUD, a explicação de cada funcionalidade e o código utilizado.

---

**Arquivo principal: https://github.com/IngridCamille/Desafio-Logica-PIT/blob/1371e2c7884ae983324387a6322c4eb6e53cc49a/Avalia%C3%A7%C3%A3opython.py**

**Site de Apoio a compreensão visual do Projeto: https://auralynstudies.neocities.org/**

**Site do Roteiro de apresentação: https://auralynstudies.neocities.org/apresentacao**

O código completo do sistema está apresentado neste README e também organizado no arquivo principal do projeto.
