# Explicação Tela Home #
     
     
> A Tela Home possui uma imagem da logo da empresa Overhaul juntamente 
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

TextField , GridView e boxShadow
***

# __CÓDIGO DE IMPLEMENTAÇÃO - Tela Home__ #
## TextField 

 
    List<Carros> mainCarros = allCarros.take(4).toList();

    void pesquisaCar(String query) {
      final suggestion = allCarros.where((carro) {
        final carroNome = carro.nome.toLowerCase();
        final input = query.toLowerCase();
        return carroNome.contains(input);
      }).toList();

      setState(() {
        this.query = query;
        carros = suggestion;
      });
    }

    @override
    Widget build(BuildContext context) {
      return Scaffold(
        body: SingleChildScrollView(
          child: Column(
            children: [
              const SizedBox(height: 20),
              // Logo
              Align(
                alignment: Alignment.center,
                child: Container(
                  width: 140,
                  height: 100,
                  decoration: const BoxDecoration(
                    image: DecorationImage(
                      image: AssetImage('assets/logo.png'),
                    ),
                  ),
                ),
              ),
              // Barra de pesquisa
              Padding(
                padding: const EdgeInsets.symmetric(horizontal: 16.0),
                child: Container(
                  decoration: BoxDecoration(
                    color: Colors.white,
                    borderRadius: BorderRadius.circular(30),
                    boxShadow: [
                      BoxShadow(
                        color: Colors.black.withOpacity(0.2),
                        blurRadius: 10,
                        offset: const Offset(0, 5),
                      ),
                    ],
                  ),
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
              // Lista de carros pesquisados
              
              if (query.isNotEmpty)
                SizedBox(
                  height: 200,
                  child: ListView.builder(
                    itemCount: carros.length,
                    itemBuilder: (context, index) {
                      final carro = carros[index];
                      return ListTile(
                        leading: Image.asset(
                          carro.image,
                          fit: BoxFit.cover,
                          height: 100,
                          width: 90,
                        ),
                        title: Text(carro.nome),
                        subtitle: Column(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Text(carro.preco, style: TextStyle(color: const Color.fromARGB(255, 72, 72, 72))),
                            Row(
                              children: [
                                const Icon(Icons.star, color: Colors.yellow, size: 16),
                                Text(carro.avaliacao.toString(), style: TextStyle(color: const Color.fromARGB(255, 73, 73, 73))),
                              ],
                            ),
                          ],
                        ),
                        onTap: () => Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) => DetalhesCarro(carro: carro),
                          ),
                        ),
                      );
                    },
                  ),
                ),


## GridView 

                          child: const Padding(
                            padding: EdgeInsets.only(right: 30.0, top: 25.0),
                            child: Text(
                              'Ver Tudo',
                              style: TextStyle(
                                fontSize: 16,
                                color: Color.fromARGB(255, 56, 56, 56),
                              ),
                            ),
                          ),
                        ),
                      ],
                    ),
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


# boxShadow

    @override
    Widget build(BuildContext context) {
      return SizedBox(
        height: 140,
        child: ListView.builder(
          scrollDirection: Axis.horizontal,
          itemCount: images.length,
          itemBuilder: (context, index) {
            return Container(
              margin: const EdgeInsets.all(10.0),
              width: 120,
              height: 120,
              decoration: const BoxDecoration(
                shape: BoxShape.circle,
                boxShadow: [
                  BoxShadow(
                    color: Colors.white,
                    blurRadius: 4.0,
                    offset: Offset(0, 1),
                  ),
                ],
              ),
              child: ClipOval(
                child: Image.asset(
                  images[index],
                  fit: BoxFit.cover,
                  width: 120,
                  height: 120,
                ),
              ),
            );
          },
        ),
      );
    }
  