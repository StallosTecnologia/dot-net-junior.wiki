A camada de logica de negócios tem por finalidade impor regras para que a aplicação se comporte de forma que corresponda as regras do ambiente em questão, esta camada deverá sem implementada na biblioteca de classe **LogicaNegocio** e as regras a serem implementadas nesta camada serão:

1. Se o cliente for pessoa Física validar o numero do CPF com algorítimo de validação de CPF.
2. Se o cliente for pessoa Jurídica validar o numero do CNPJ com algorítimo de validação de CNPJ.
3. Se o cliente for pessoa Jurídica será obrigatório que seu endereço seja comercial.
4. Antes de inserir qualquer cliente deverá ser verificado se já não existe no sistema o cliente não poderá ser duplicado no ambiente
