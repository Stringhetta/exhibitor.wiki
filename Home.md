## **1. Introdução**

O Expositor é uma plataforma web desenvolvida em Java com o uso do Spring Framework, Hibernate, PostgreSQL, Thymeleaf e Bootstrap. A sua finalidade principal é permitir que os usuários registrem contas e, após o login, criem anúncios de produtos ou serviços que desejam vender. Outros usuários, podem visualizar estes anúncios.

### **Funcionalidades do sistema:**

**Registro e Login de Usuários:** Os usuários podem criar uma conta e fazer login no site, o que lhes permite acessar recursos adicionais, como a criação de anúncios.

**Criação de Anúncios:** Os usuários autenticados têm a capacidade de criar anúncios. Eles podem fornecer informações detalhadas sobre o item ou serviço que desejam vender, incluindo título, descrição, foto, preço e informações de contato.

**Exibição de Anúncios:** Todos os usuários, podem navegar e visualizar os anúncios criados por outros usuários. Isso permite que as pessoas vejam os produtos ou serviços disponíveis na plataforma.

**Integração com WhatsApp:** O sistema inclui uma funcionalidade que permite que os interessados em um anúncio entrem em contato facilmente com o criador do anúncio através do WhatsApp. Isso é uma ferramenta muito eficiente, uma vez que facilita as comunicações entre compradores e vendedores, ele fornece uma maneira conveniente para as pessoas se conectarem e realizarem transações de compra e venda de forma facilitada e efetiva.

No geral, o sistema proporciona uma plataforma onde os usuários podem publicar anúncios de itens que desejam vender e onde outros usuários podem procurar e visualizar esses anúncios. Ele fornece uma maneira conveniente para as pessoas se conectarem e realizarem transações de compra e venda.

A motivação para eu ter escolhido essa vertente de software foi por já ter trabalhado em um site de vendas e por entender a importância desse tipo de aplicação para os usuários.

### Algumas prints do sistema:

![login](https://github.com/Stringhetta/exhibitor/assets/79863298/dacbd190-9a3f-41af-b50e-bad0785e71af)

![Home](https://github.com/Stringhetta/exhibitor/assets/79863298/a8ace0a8-b81d-479e-b217-bcd93fe100f4)

![anuncios](https://github.com/Stringhetta/exhibitor/assets/79863298/5d18443f-0c01-48c7-8a76-f566b0a2250a)

## **2. Padrões de Projeto**

**Factory Pattern (Padrão Factory):**
O padrão Factory é utilizado para criar objetos de uma família relacionada de classes sem especificar explicitamente a classe exata a ser instanciada. No Expositor, a classe WhatsAppURLFactory atua como uma fábrica para criar URLs do WhatsApp. Ela encapsula a lógica de criação do URL, incluindo a formatação do número de telefone e a codificação da mensagem dinâmica. A interface UrlMethods define os métodos necessários para criar o URL, e a classe concreta WhatsAppURLFactory implementa esses métodos. Isso permite que o código cliente crie URLs do WhatsApp sem precisar conhecer todos os detalhes da sua criação.

**Builder Pattern (Padrão Builder):**
O padrão Builder é usado para criar objetos complexos, onde a construção do objeto envolve muitos parâmetros. No Expositor, MessageData representa os dados necessários para criar um link do WhatsApp, que inclui informações como o número de telefone, nome de usuário e nome do anúncio. Usando para construir objetos MessageData de forma fluente, permitindo que os campos sejam configurados individualmente através dos métodos setPhoneNumber, setUsername e setAdName. Uma vez que todos os campos necessários tenham sido definidos, o método build é chamado para criar uma instância imutável do objeto.

**Facade Pattern (Padrão Facade):**
É um padrão de projeto estrutural que fornece uma interface unificada e simplificada para um conjunto de interfaces em um subsistema mais amplo. Ele atua como uma "fachada" que oculta a complexidade do sistema subjacente, tornando mais fácil para os clientes interagirem com ele.
No Expositor, o padrão Facade é usado para fornecer uma interface simplificada para interagir com um banco de dados por meio do JDBC (Java Database Connectivity). 
A classe DataBaseFacade atua como uma fachada que simplifica a interação com o banco de dados. Ela oculta detalhes complexos relacionados à conexão, consulta e desconexão do banco de dados, expondo métodos simples para os clientes que desejam realizar operações no banco de dados.

**Padrão Strategy (Estratégia):**
A ideia do padrão de projeto Strategy é permitir que você tenha várias estratégias diferentes para realizar a mesma ação (nesse caso, a busca de anúncios), e você pode escolher qual estratégia usar em tempo de execução. Outras estratégias podem ser criadas para buscar anúncios de maneiras diferentes, e você pode alternar entre essas estratégias conforme necessário. Isso proporciona flexibilidade e extensibilidade ao seu sistema.

**Observer (Observador):**
O padrão Observer é usado para criar um mecanismo de assinatura e notificação, onde um objeto (o "sujeito") mantém uma lista de objetos dependentes (os "observadores") que desejam ser notificados sempre que o estado do sujeito muda.
Observer foi usado no Expositor para notificar os observadores, sempre que novos anúncios são criados por usuários.

**Snippet de cada padrão:**
**Factory:**
	private String contactAdvertiser(@PathVariable("id") Long id) {
		
		MessageData msgData = this.productService.getMessageData(id);	
		WhatsAppURLFactory wppLink = new WhatsAppURLFactory();
		String link = wppLink.generateWhatsAppURL(msgData.getPhoneNumber(),    msgData.getUsername(), msgData.getAdName());
	
		return "redirect:" + link;
	}

**Facade:**

public MessageData getMessageData(Long id) {
		
		String userName="", adName="", phoneNumber="";
		
		DataBaseFacade dbfacade = new DataBaseFacade();
		dbfacade.connect();
		
		String query = "SELECT u.username, p.nome, u.phone_number  \r\n"
				+ "FROM produto p left join user_tb u \r\n"
				+ "on p.user_id = u.user_id\r\n"
				+ "where p.id = ?";

**Builder:**

		return new MessageData.Builder()
							  .setUsername(userName)
							  .setAdName(adName)
							  .setPhoneNumber(phoneNumber)
							  .build();
			
	}

**Strategy:**

`public class MyAdsSearchStrategy implements AdsSearchStrategy {`
   `private ProductService productService;`
   `public MyAdsSearchStrategy(ProductService productService) {`
       `this.productService = productService;`
   `}`
   `@Override`
   `public List<ProductModel> searchAds(Long userId) {`
       `return productService.getMyAdsList(userId);`
   `}`
`}`

**Observer:**

`package com.poo.exhibitor.observer;`
`public class AdDisplay implements Observer {`
   `private String displayedAd;`
   `public AdDisplay() {`
       `displayedAd = "Nenhum anúncio disponível.";`
   `}`
   `@Override`
   `public void update(String newAd) {`
       `displayedAd = newAd;`
   `}`
   `public String getDisplayedAd() {`
       `return displayedAd;`
   `}`
`}`

## **3. Princípios de Projeto**

**The Single Responsibility Principle (SRP):**
O princípio da Responsabilidade Única é aplicado em várias partes do projeto. Por exemplo, na classe DataBaseFacade, cada método (connect(), disconnect(), executeQuery()) tem uma única responsabilidade bem definida: conectar ao banco de dados, desconectar e executar consultas, respectivamente.

**The Dependency Inversion Principle (DIP):**
O princípio da Inversão de Dependência é aplicado indiretamente. A classe DataAcessTest depende da interface DataBaseInterface, que é uma abstração. Essa dependência em relação à interface em vez de uma implementação concreta segue o DIP, pois a classe DataAcessTest não depende diretamente de detalhes de implementação.

**The Open-Closed Principle (OCP):**
A classe ProductService segue o princípio OCP, pois está fechada para modificação e aberta para extensão. Ela pode ser estendida de várias maneiras para adicionar novos comportamentos relacionados a produtos sem alterar o código existente na classe ProductService. Isso ajuda a criar um sistema mais flexível e fácil de manter.

**Snippet de cada princípio:**

**The Single Responsibility Principle (SRP): // The Dependency Inversion Principle (DIP):**

public void connect()
public void disconnect()
public ResultSet executeQuery

**The Open-Closed Principle (OCP):**

public class ProductService {
	
	@Autowired
	private ProductRepository productRepository;
	
	
	public List<ProductModel> getProductList(){
		Iterable<ProductModel> productIterable = this.productRepository.findAll();
		return Streamable.of(productIterable).toList();
	}
	
	public void save(ProductModel product) {
		this.productRepository.save(product);
	}

## **4. Framework:**
O Spring Framework é amplamente utilizado na indústria de desenvolvimento de software Java e é conhecido por sua flexibilidade, escalabilidade e facilidade de manutenção. Ele é uma escolha popular para o desenvolvimento de aplicativos empresariais e oferece uma ampla variedade de recursos e extensões para atender a diferentes necessidades de desenvolvimento, foi escolhido pela facilidade de implementar um programa web.

**Snippet do Framework:**
Controlador Spring MVC:

	@GetMapping("/myAds/delete/{id}")
	public String deleteAd(@PathVariable("id") Long id){
		this.myAdsService.deleteMyAd(id);
		return "redirect:/myAds";
		
	}

**Vantagens:**
Simplifica o desenvolvimento Java.
Melhora a modularidade e manutenibilidade.
Oferece ampla variedade de módulos.

**Desvantagens:**
Curva de aprendizado íngreme para iniciantes.
Pode ser excessivo para projetos simples.
Requer configuração e pode complicar projetos pequenos.

## **5. Conclusão:**

Foi bastante interessante criar algo realmente focado nas boas práticas e usando padrões de projetos para cada situação, é mais complicado seguir a risca, mas pretendo seguir aplicando tudo que aprendi nessa matéria, em todos os sistemas que eu colocar a mão, pois boas práticas, boa aplicação de padrãoes de projetos, definitivamente é algo necessário para um bom desenvolvedor, espero cada vez mais me tornar melhor nisso.

**Dificuldades encontradas:**
Tive algumas dificuldades na configuração e uso do Spring Framework e também no uso do Thymeleaf para front, mas depois que consegui compreender, fluiu melhor.

## **6. Autores:**
Matheus Stringhetta 12111BSI246
