
public class Produtos {
    protected String nome;
    protected double preco;
    protected int estoque;

    public Produtos(String nome, double preco, int estoque) {
        this.nome = nome;
        this.preco = preco;
        this.estoque = estoque;

    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return nome;
    }

    public void setPreco(double preco) {
        this.preco = preco;
    }

    public double getPreco() {
        return preco;
    }

    public void setEstoque(int estoque) {
        this.estoque = estoque;
    }

    public int getEstoque() {
        return estoque;
    }

    public void exibir() {
        System.out.println("nome "+ nome);
        System.out.println("preco " + preco);
        System.out.println("estoque " + estoque);

    }
}
