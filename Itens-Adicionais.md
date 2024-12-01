# **Explicação Itens Adicionais**

***

> Logo abaixo o botão "Itens Adicionais" irá indicar uma lista com todos os itens opcionais disponíveis do veículo e um botão "Marcar Test Drive" que ao clicar o cliente será direcionado ao site na área de agendamento do test drive do veículo escolhido.

***

# __Tela Itens Adicionais__ #

![image](https://github.com/user-attachments/assets/6fa676fa-e06d-4744-94ed-36900353ef62)

***
# __WIDGETS__ #

ElevatedButton e IconButton
***

# __CÓDIGO DE IMPLEMENTAÇÃO - Tela Home__ #
## ElevatedButton

                  child: ElevatedButton(
                    onPressed: _launchURL, // Chamando o método _launchURL ao clicar
                    style: ElevatedButton.styleFrom(
                      backgroundColor: const Color.fromARGB(255, 30, 30, 30), // Cor de fundo ajustada
                      padding: const EdgeInsets.symmetric(horizontal: 40, vertical: 15),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(8),
                      ),
                    ),
                    child: const Text(
                      'Marcar Test Drive',
                      style: TextStyle(fontSize: 18, color: Colors.white), // Ajuste de cor do texto
                    ),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    ),
      );
                    }

                  void _launchURL() async {
                    final Uri url = Uri.parse('https://lenamenezes.github.io/overhaul-site/test-drive.html#');

                    // Verifique se a URL pode ser lançada
                    if (await canLaunchUrl(url)) {
                      try {
                        await launchUrl(
                          url,
                          mode: LaunchMode.externalApplication, // Abre o link no aplicativo externo
                        );
                      } catch (e) {
                        debugPrint('Erro ao tentar abrir a URL: $e');
                      }
                    } else {
                      debugPrint('Não foi possível abrir a URL.');
                    }
                  }

## IconButton

    @override
    Widget build(BuildContext context) {
      return Scaffold(
        backgroundColor: Colors.black,
        appBar: AppBar(
          backgroundColor: Colors.black,
          elevation: 0,
          leading: IconButton(
            icon: const Icon(Icons.arrow_back, color: Colors.white),
            onPressed: () {
              Navigator.pop(context);
            },
          ),