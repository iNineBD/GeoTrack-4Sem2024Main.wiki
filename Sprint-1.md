<h1 align="center">🚨Sprint 1 - 09/09/2024 a 29/09/2024</h1>

# 🎯 Objetivos da Sprint

Desenvolver interações com o mapa, contendo as funções de arrastar e ampliar, para navegar com facilidade pela área geográfica de interesse e ter uma visão detalhada dos dados plotados no mapa. Além disso, aplicar uma visão clara da geolocalização a partir do uso de marcadores, exibindo os pontos de localização no mapa, representando as paradas nos trajetos coletados.

Definição de filtros, sendo eles:
- Por pessoa, através de uma lista de nomes, obtendo os seus respectivos dispositivos;
- Por intervalo de tempo, utilizando um calendário, para trazer os resultados restritos ao período selecionado.
 
Por fim, desenvolver um ambiente de armazenamento e consulta de dados de geolocalização, gerados por IOTS, de maneira rápida e confiável.

# Diagrama de Entidade de Relacionamento (DER)

## Modelo Lógico
![image](https://github.com/user-attachments/assets/6d7e7633-f4f6-4bcb-a950-f102dd1ed074)

# 📌 Pontos de Parada
São considerados pontos de parada, o período em que um dispositivo permanece em uma mesma área por mais de 15 min, os mesmos são representados por "Marcadores".

Iniciando a aplicação, o usuário é recebido por uma tela de apresentação que contem um mapa e uma aba na lateral esquerda, que ao clicar, exibe a opção de "Home" e "Filtrar". Ao selecionar "Filtrar" é possível iniciar as seguintes consultas:
- Usuários
- Dispositivo 
- Período 

Para visualizar as paradas de uma pessoa, o usuário deve selecionar o "Usuário" clicando em cima do nome desejado, a partir dessa busca, o nome escolhido pode ter um ou mais dispositivo, desta forma, deve-se escolher um dispositivo para seguir a consulta clicando no campo "Dispositivo" e selecionando. Em seguida, inserir o período de tempo em que deseja visualizar, clicando em uma data de inicio e uma de fim no calendário. Para finalizar, basta clicar "Consultar". 
Deste modo, o resultado será uma tela com um ou vários pontos de paradas referentes a uma pessoa, um dispositivo, em um certo intervalo de tempo. 

https://github.com/user-attachments/assets/4128487b-0f7e-4f38-b1b4-d9d4b1c8c134

# 📝Conclusão da Sprint

Ao término desta sprint, atingimos todos os objetivos estabelecidos. Implementamos com sucesso as interações com o mapa, garantindo a execução das funções de arrastar, ampliar e uma visualização clara da geolocalização utilizando marcadores, para exibir os pontos de parada no trajeto. 

Também foi realizado a definição de filtros por pessoa, dispositivo e intervalo de tempo. Além disso, foi iniciada a estruturação do banco de dados relacional em nuvem.


# 📉Burndown 

![Captura de tela de 2024-09-29 02-08-01](https://github.com/user-attachments/assets/e10cf705-358c-4a7f-a4d6-57d7ad7c8014)
