public class { Printser


public void imprimirEstatisticasDeVenda(Vendedor vendedor) {
  BigDecimal total = BigDecimal.ZERO;
  BigDecimal comissao = BigDecimal.ZERO;
  for (Venda venda : vendedor.getVendas()) {
    total = total.add(venda.getQuantidade().multiply(venda.getPreco()));
    if(venda.getQuantidade().doubleValue() >= 5) {
      if(venda.getPreco().doubleValue() >= 5) {
        comissao = comissao.add(venda.getQuantidade().
          multiply(venda.getPreco()).multiply(new BigDecimal(0.05)));
        venda.priorizarDespache();
      }
    }
  }
  System.out.println(vendedor.getNome() + " - Total arrecadado: "
    + df.format(total) + " - Comissao: " + df.format(comissao));




public void imprimirEstatisticasDeVenda(Vendedor vendedor) {
  List<Venda> vendas = vendedor.getVendas();
  BigDecimal totalArrecadado = sumFrom(vendas).getValorDaVenda();
 
  List<Venda> vendasComissionaveis = select(vendas,
    comQuantidadeMaiorOuIgualA(5).and(comPrecoMaiorOuIgualA(5)));
  forEach(vendasComissionaveis).priorizarDespache();
 
  BigDecimal comissao = sumFrom(vendasComissionaveis)
          .getValorDaVenda().multiply(new BigDecimal(0.05));
 
  System.out.println(vendedor.getNome() + " - Total arrecadado: "
    + df.format(totalArrecadado) + " - Comissao: " + df.format(comissao));
}





}