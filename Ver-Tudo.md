# **Explicação Tela Ver Tudo**

***
   > Essa tela listará os carros disponíveis com uma breve descrição sendo o nome, uma foto do veículo, preço, modelo, avaliação e um botão "Ver detalhes" que irá carregar a tela de "Detalhes do Carro". A barra de pesquisa acima ao procurar o nome do carro será apresentado ao usuário somente o carro pesquisado e as marcas parceiras logo abaixo.

***


# __Tela Ver Tudo__ #

![image](https://github.com/user-attachments/assets/1be3ee1b-b20d-49b7-84f7-90d083ca42a2)
***

# __WIDGETS__ #

Transform e TextField
***

# __CÓDIGO DE IMPLEMENTAÇÃO - Tela Home__ #
## Transform
                              Transform(
                                transform: Matrix4.identity()..scale(-1.0, 1.0),
                                alignment: Alignment.center,
                                child: ClipRRect(
                                  borderRadius: BorderRadius.circular(10),
                                  child: Image.asset(
                                    carro.image,
                                    width: 200,
                                    height: 180,
                                    fit: BoxFit.cover,
                                  ),
                                ),
                              ),

## TextField
          
              child: TextField(
                controller: controller,
                decoration: const InputDecoration(
                  prefixIcon: Icon(Icons.search),
                  hintText: 'Pesquisar carros',
                  border: InputBorder.none,
                  contentPadding: EdgeInsets.symmetric(vertical: 15.0),
                ),
                onChanged: pesquisaCar,
              ),
            ),
          ),