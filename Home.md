# Grafo de Colaboração de Filmes e Artistas
Este projeto implementa um grafo de colaboração entre filmes com base em artistas comuns, utilizando dados fornecidos pelo IMDB. O objetivo é criar uma representação gráfica onde os vértices são filmes e as arestas indicam que os filmes compartilham artistas no elenco.

## Funcionalidades
Leitura e processamento de arquivos TSV (tab separated values) fornecidos pelo IMDB.
Armazenamento de dados de artistas e filmes em estruturas de dados dinâmicas.
Construção de um grafo de filmes com base em colaborações de artistas.
Exportação do grafo no formato DOT, compatível com Graphviz, para visualização gráfica.

## Estruturas de Dados Utilizadas
Array dinâmico para armazenar artistas.
Lista de adjacências para representar o grafo de filmes.

## Arquivos de Entrada
name.basics.tsv.gz: Contém informações sobre os artistas, incluindo IDs, nomes, anos de nascimento e morte, profissões e IDs dos filmes de destaque.
title.basics.tsv.gz: Contém informações sobre os filmes, incluindo IDs, títulos e outros detalhes.

## Como Executar
Compile o código fonte usando um compilador C.
Execute o programa, fornecendo os arquivos de entrada necessários.
O programa gerará um arquivo input.dot que pode ser transformado em uma imagem usando o Graphviz com o comando dot -Tsvg input.dot > output.svg.

## Requisitos
Compilador C compatível (ex: GCC)
Bibliotecas padrão de C
Ferramenta Graphviz para visualização do grafo

## Objetivo Educacional
Este projeto foi desenvolvido como parte de um trabalho acadêmico para aplicar conceitos de estruturas de dados, manipulação de arquivos e algoritmos de grafos em um contexto real.
