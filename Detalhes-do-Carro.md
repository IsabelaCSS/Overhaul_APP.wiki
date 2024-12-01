# **Explicação Tela Detalhes do Carro** 

***

  >  Nessa tela é mostrado ao usuário uma foto e descrição sobre o carro, obtendo informações de quais cores estão disponíveis, avaliação, modelos e preço do automóvel. Caso o usuário ter interesse de compra do veículo, o botão "Comprar" direcionará o usuário ao site da Overhaul, onde o cliente poderá realizar a compra do carro com as informações escolhidas no aplicativo. 

***

# __Tela Home__ #

![image](https://github.com/user-attachments/assets/8aa33334-b06a-4691-a462-b6f53a4e458b)

***
# __WIDGETS__ #

Image e ListTile
***

# __CÓDIGO DE IMPLEMENTAÇÃO - Tela Home__ #
## Imagem

        body: SingleChildScrollView(
          child: Column(
            children: [
              Image.asset(
                carro.image, // Imagem do carro
                width: 440,
                height: 320,
                fit: BoxFit.cover,
              ),

## ListTile
                    ListTile(
                      contentPadding: EdgeInsets.zero,
                      title: Text(
                        '  ${carro.nome}', // Nome do carro
                        style: const TextStyle(
                          fontWeight: FontWeight.bold,
                          fontSize: 28,
                        ),
                      ),
                      subtitle: Column(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: [
                          const SizedBox(height: 0),
                          Text(
                            '     Modelo: ${carro.modelo}', // Modelo do carro
                            style: const TextStyle(fontSize: 17),
                          ),
                          Text(
                            '     Preço: ${carro.preco}', // Preço do carro
                            style: const TextStyle(fontSize: 17),
                          ),
                        ],
                      ),
                      trailing: Row(
                        mainAxisSize: MainAxisSize.min,
                        children: [
                          const Icon(Icons.star, color: Colors.yellow),
                          const SizedBox(width: 5),
                          Text('(${carro.avaliacao})         '), // Avaliação do carro
                        ],
                      ),
                    ),

