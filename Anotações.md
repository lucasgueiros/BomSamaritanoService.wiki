
# O que é necessário?

* CRUD de Contribuinte (associado/colaborador
* Consultar entre associados (sem colaboradores).
* Gerar folhas de pagamento.
* Inserir pagamentos realizados.
* Consultar pagamentos faltantes.

# Informações
Computador: Windows 7 Profissional (32bits).

# Previsão de problemas:

1. Banco de Dados (vou instalar postgreesql lá, tá ótimo)
2. Gerar folhas de pagamento (ok)
3. Acentuação (por que vai mudar de sistema)
4. Arquivos de configuração (ok)

# Para abrir o arquivo no Browser:

File htmlFile = new File(url);

Desktop.getDesktop().browse(htmlFile.toURI());

# Para fazer configurações
https://docs.oracle.com/javase/8/docs/technotes/guides/preferences/overview.html
http://www.vogella.com/tutorials/JavaPreferences/article.html

# Inforamações

Associado
* Nomes
* Nasc. (<data atual)
* Faixa etária -> mr udar para data de nascimento, faça caso necessário método para descobrir a idade
* Identidade, Org. exp. identidade ( https://pt.stackoverflow.com/questions/121593/quantidade-de-caracteres-do-cpf-cnpj-e-rg )
* Número de filho (>=0)
* CPF ( http://www.geradorcpf.com/algoritmo_do_cpf.htm )
* Tit. eleitoral ( https://pt.wikipedia.org/wiki/T%C3%ADtulo_eleitoral#C%C3%A1lculo_do_d%C3%ADgito_verificador )
* Profissao (use ID, para evitar repetir)
* Tel. (tem que ter formatação)
* End., Numero, Bairro,Cidade
* FAcebook
* E-mail (verificar)
* NIS (o que é? qual o formato)
* REligião (evitar repetição)
* Data de associação.(<=data atual)

string que não deve ter repetidos: religião, profissão

Colaborador
* Nome
* Endereço (rua e bairro, talvez numero da casa)
* telefone

Contribuicao
* VAlor  (sempre em reais? melhor ter uma classe por causa dos centavos e da formatação)
* Mes ao qual se refere
* Ano ao qual se refere
* Nº do título de doação (como vou gerar isso?)
* Data da coleta (<=data atual)

# Problemas

* O que são Titulos de Publicidade?
* Só coloco Cidade nos endereços? Precisa? Estado e País? CEP?
* ADicionar mensagens aos THROWS
* melhorar classes básicas

# anotacoes

## como verificar se só tem números?
! numero.matches("[0-9]+")

## como calcular idade
LocalDate birthdate = new LocalDate (1970, 1, 20);

LocalDate now = new LocalDate();

Years age = Years.yearsBetween(birthdate, now);