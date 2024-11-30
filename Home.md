# Explicação Tela Home #
     
     
A Tela Home possui uma imagem da logo da empresa Overhaul juntamente 
com uma barra de pesquisa abaixo onde o usuário irá buscar sobre o produto
desejado, em seguida é apresentado um carrossel com as marcas automotivas 
parceiras sendo elas: BMW, Mercedes, Nissan, Toyota e Audi. 
     Os carros mais vendidos são divulgados, indicando o nome do veiculo, 
marca, preço e avaliação geral do produto, ao clicar no carro escolhido 
a página "Detalhes do Carro" será carregada. 
     No rodapé é exibido as principais informações da empresa, sendo o 
slogan da empresa, endereço e formas de contato como o email e o número 
de telefone.

***

# __Tela Home__ #

![image](https://github.com/user-attachments/assets/75e12da0-9ea5-4451-beaf-de50a2dce30f)

***

# __WIDGETS__ #

Button, GridView 

# __CODIGO DE IMPLEMENTAÇÃO - Tela Home__ #

const SizedBox(height: 10),
                    GridView.count(
                      shrinkWrap: true,
                      crossAxisCount: 2,
                      mainAxisSpacing: 10,
                      crossAxisSpacing: 10,
                      childAspectRatio: 0.75,
                      physics: const NeverScrollableScrollPhysics(), // Exibe apenas os 4 principais carros
                      padding: const EdgeInsets.symmetric(horizontal: 12.0), // Margem lateral
                      children: mainCarros.map((carro) {
                        return GestureDetector(
                          onTap: () {
                            Navigator.push(
                              context,
                              MaterialPageRoute(
                                builder: (context) => DetalhesCarro(carro: carro),
                              ),
                            );
                          },
                          child: ProductCard(
                            imagePath: carro.image,
                            productName: carro.nome,
                            preco: carro.preco,
                            avaliacao: carro.avaliacao,
                          ),
                        );
                      }).toList(),
                    ),
