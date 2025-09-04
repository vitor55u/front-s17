Mini-projeto 1 – RESTful (Uso de API Externa)
O propósito deste projeto é desenvolver uma página na internet que utilize a API OpenWeatherMap, mostrando informações meteorológicas como temperatura, umidade e clima, de acordo com a cidade que o usuário informar.
A requisição foi feita utilizando a função fetch, que entrega os dados no formato JSON.
Um sistema de manejo de erros foi criado para lidar com situações como cidades que não existem ou falhas na conexão, garantindo que o usuário receba uma mensagem clara ao invés de a aplicação falhar. Isso é essencial para a confiabilidade da aplicação e para uma experiência positiva do usuário.

Mini-projeto 2 – WebSockets (Comunicação em Tempo Real)
Este projeto desenvolve um chat em tempo real, onde as mensagens enviadas por um usuário são exibidas instantaneamente para todos os outros que estão conectados.
A interação foi realizada através de WebSockets, que criam uma conexão constante e bidirecional entre o cliente e o servidor.
Esse método é mais eficiente do que o tradicional HTTP, uma vez que elimina a necessidade de solicitações repetidas para conferir mensagens novas. Desse modo, o sistema reduz o tráfego desnecessário e oferece uma experiência fluida ao usuário.

Mini-projeto 3 – GraphQL (Consulta Eficiente de Dados)
Neste projeto, foi utilizada a API pública Countries GraphQL para buscar informações sobre países.
A query realizada foi:
query {
country(code: "BR") {
name
capital
currency
}
}
Essa consulta obtém apenas os dados fundamentais (nome, capital e moeda) do país escolhido.
Diferente de uma requisição REST tradicional, que poderia trazer uma quantidade excessiva de informações desnecessárias, o GraphQL refina a busca e a torna mais eficiente, disponibilizando somente os dados que realmente são necessários para a aplicação.
