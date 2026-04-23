# Atividade 01 - Princípios de POO

### Linguagem escolhida:
Kotlin, e estruturado certinho com POO: encapsulamento, herança, sobrescrita e polimorfismo.*
```

open class Veiculo(
    private var marca: String,
    private var modelo: String,
    private var ano: Int
) {

    
    fun getMarca(): String {
        return marca
    }

    fun setMarca(marca: String) {
        this.marca = marca
    }

    fun getModelo(): String {
        return modelo
    }

    fun setModelo(modelo: String) {
        this.modelo = modelo
    }

    fun getAno(): Int {
        return ano
    }

    fun setAno(ano: Int) {
        this.ano = ano
    }

  
    open fun exibirDetalhes(): String {
        return "$marca $modelo, $ano"
    }
}


class Carro(
    marca: String,
    modelo: String,
    ano: Int,
    private var numeroDePortas: Int
) : Veiculo(marca, modelo, ano) {

    fun getNumeroDePortas(): Int {
        return numeroDePortas
    }

    fun setNumeroDePortas(numeroDePortas: Int) {
        this.numeroDePortas = numeroDePortas
    }

    override fun exibirDetalhes(): String {
        return "Carro: ${getMarca()} ${getModelo()}, ${getAno()}, $numeroDePortas portas"
    }
}


class Moto(
    marca: String,
    modelo: String,
    ano: Int,
    private var cilindrada: Int
) : Veiculo(marca, modelo, ano) {

    fun getCilindrada(): Int {
        return cilindrada
    }

    fun setCilindrada(cilindrada: Int) {
        this.cilindrada = cilindrada
    }

    override fun exibirDetalhes(): String {
        return "Moto: ${getMarca()} ${getModelo()}, ${getAno()}, ${cilindrada}cc"
    }
}


fun main() {


    val carro = Carro("Toyota", "Corolla", 2022, 4)
    val moto = Moto("Honda", "CB500", 2021, 500)

   
    println(carro.exibirDetalhes())
    println(moto.exibirDetalhes())

    val listaVeiculos = mutableListOf<Veiculo>()

    listaVeiculos.add(carro)
    listaVeiculos.add(moto)


    listaVeiculos.add(Carro("Ford", "Fiesta", 2020, 4))
    listaVeiculos.add(Moto("Yamaha", "MT-07", 2022, 700))

    println("\nLista de veículos:")
    for (veiculo in listaVeiculos) {
        println(veiculo.exibirDetalhes()) // Polimorfismo
    }
}
```

### O que esse código atende
- Encapsulamento → atributos private
- Getters e Setters
- Herança (Carro e Moto herdam de Veiculo)
- Sobrescrita (override)
- Polimorfismo (lista de Veiculo)
- Instanciação de objetos
- Saída no console

### Saída esperada:
```
Carro: Toyota Corolla, 2022, 4 portas
Moto: Honda CB500, 2021, 500cc

Lista de veículos:
Carro: Toyota Corolla, 2022, 4 portas
Moto: Honda CB500, 2021, 500cc
Carro: Ford Fiesta, 2020, 4 portas
Moto: Yamaha MT-07, 2022, 700cc
```
