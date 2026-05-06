O PertoDeMim é uma plataforma focada em conectar prestadores de serviços informais
 (quem não tem CNPJ ou empresa aberta) aos seus vizinhos. O diferencial é o foco no bairro, 
oferecendo uma solução simples e gratuita para quem quer trabalhar perto de casa com conexão direta entre vizinhos, sem taxas abusivas e com foco na localidade.


Onde o site vai ficar:No Railway por ser uma alternativa sólida, de baixa complexidade para o deploy inicial e grátis.

Onde os dados serão salvos: No banco de dados MySQL.estratégia será manter a mesma engine tanto no desenvolvimento local quanto na produção (nuvem), evitando bugs de compatibilidade.


Segurança: As senhas nunca ficarão expostas. Usarei um arquivo escondido chamado .env. 
 (utilizando a biblioteca python-dotenv), garantindo que dados sensíveis não sejam enviados para o repositório público


Público-alvo: Prestadores informais que não possuem CNPJ e buscam simplicidade.



