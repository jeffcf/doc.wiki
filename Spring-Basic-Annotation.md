@SpringBootApplication
= @SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan


***

@ComponentScan 
註解所在類的同級類和同級目錄下的所有類，所以對於一個Spring Boot項目，
一般會把入口類放在頂層目錄中，這樣就能夠保證源碼目錄下的所有類都能夠被掃描到。