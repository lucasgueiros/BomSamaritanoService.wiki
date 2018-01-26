# Informações
Computador: Windows 7 Profissional (32bits).

## Para abrir o arquivo no Browser:

File htmlFile = new File(url);

Desktop.getDesktop().browse(htmlFile.toURI());

$# Para fazer configurações
https://docs.oracle.com/javase/8/docs/technotes/guides/preferences/overview.html
http://www.vogella.com/tutorials/JavaPreferences/article.html

## como calcular idade
LocalDate birthdate = new LocalDate (1970, 1, 20);

LocalDate now = new LocalDate();

Years age = Years.yearsBetween(birthdate, now);