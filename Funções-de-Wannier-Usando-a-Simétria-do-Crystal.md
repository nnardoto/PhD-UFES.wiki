# Introdução
* Proposta Original: [Construction of maximally-localized Wannier functions using crystal symmetry](https://doi.org/10.1016/j.cpc.2022.108645)
* Github do Projeto: https://github.com/wannier-utils-dev/symWannier

A ideia é obter representações utilizando bases do tipo Wannier que preservem as simetrias cristalinas do sistema. 



## Passo a Passo Resumido
1. Cálculo SCF convencional ativado o "ibrav" apropriado
2. Extração dos k-points para utilizar no wannier90 através do `opengrid.x`
3. Gerar os arquivos .mnn /// com `wannier90.x -pp prefix` 
4. Rode a versão modificada do `pw2wannier90.x`
5. Converter as versões **irredutiveis** dos arquivos gerados para as versões **convencionais**
6. Obtenha as funções de Wannnier normalmente `wannier90.x prefix` 

## Passo a Passo Detalhado