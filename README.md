Prezados, hoje exploraremos a Criptografia RSA (Rivest-Shamir-Adleman), um dos sistemas de chave pública mais importantes e amplamente utilizados na segurança da informação.
O RSA foi desenvolvido em 1978 por R.L Rivest, A. Shamir e L. Adlemann, e seu nome deriva das iniciais de seus sobrenomes.
1. Princípios Matemáticos Fundamentais
A Criptografia RSA possui um fundamento matemático sólido baseado na Álgebra e, principalmente, na Aritmética Modular.
A Base da Segurança: Números Primos e Fatoração
1. Números Primos: O RSA utiliza dois parâmetros p e q, que são números primos distintos e grandes.
2. Módulo n: O produto desses primos gera o módulo n=p⋅q.
3. Problema da Fatoração: A segurança do RSA reside na dificuldade computacional de fatorar este número n grande, ou seja, de encontrar p e q a partir de n. Atualmente, não existem métodos eficientes conhecidos que quebrem o RSA para chaves de tamanho adequado.
Funções Essenciais
1. Função Totiente de Euler ϕ(n): Esta função é crucial. Ela conta quantos números inteiros positivos são menores que n e coprimos com n. Se n=p⋅q, onde p e q são primos distintos, calculamos ϕ(n) como: 
ϕ(n)=ϕ(p)⋅ϕ(q)=(p−1)⋅(q−1)
. Esta informação (p, q e ϕ(n)) deve ser mantida em segredo.
2. Inverso Modular (d): O expoente privado d é o inverso modular do expoente público e no módulo ϕ(n), de modo que e⋅d≡1(modϕ(n)). Ele é calculado usando o Algoritmo Euclidiano Estendido.
3. Teorema de Euler: Este teorema garante que a descriptografia funcione. Um corolário importante para o RSA estabelece que se e⋅d=k⋅ϕ(n)+1, então m 
ed
 ≡m(modn).
2. Funcionamento do Algoritmo RSA
O RSA é conhecido por ter um código de codificação público, chamado de chave pública.
Fase 1: Geração de Chaves
A geração de chaves envolve os seguintes passos:
1. Escolha de p e q: Dois números primos grandes e de tamanhos similares são gerados.
2. Cálculo de n: n=p⋅q.
3. Cálculo de ϕ(n): ϕ(n)=(p−1)⋅(q−1).
4. Escolha do Expoente Público (e): Escolhe-se um número e tal que 1<e<ϕ(n) e mdc(e,ϕ(n))=1. O valor e=65537 é comumente usado por ser primo e eficiente para exponenciação.
5. Cálculo do Expoente Privado (d): Encontrar d tal que e⋅d≡1(modϕ(n)).
O resultado é:
• Chave Pública: (n,e) (compartilhada).
• Chave Privada: (n,d) (secreta).
Fase 2: Criptografia (Codificação)
Antes de criptografar, a mensagem de texto deve ser convertida em uma sequência de números (pré-codificação) e separada em blocos b, onde cada bloco deve ser menor que n.
O bloco criptografado C(b) é calculado usando a chave pública (n,e): 
C(b)≡b 
e
 (modn)
Fase 3: Descriptografia (Decodificação)
O receptor usa sua chave privada (n,d) para recuperar a mensagem original b.
O bloco decodificado D(c) é calculado a partir do texto cifrado c: 
D(c)≡c 
d
 (modn)
A descriptografia reverte a criptografia, garantindo que D(C(b)) retorne ao bloco original b.
3. Aplicações Práticas e Segurança na Informação
Segurança e Confiabilidade
A Criptografia RSA é considerada confiável porque a quebra da criptografia exigiria fatorar o número n. Se um invasor soubesse ϕ(n), ele poderia facilmente encontrar p e q e, consequentemente, quebrar a chave.
Para manter a segurança, os tamanhos das chaves RSA devem ser grandes:
• 1024 bits: Considerado quebrado.
• 2048 bits: Seguro atualmente (equivalente a ~112 bits de segurança simétrica).
• 3072 bits: Recomendado para 2025 (equivalente a ~128 bits).
Aplicações na Segurança da Informação
O RSA é amplamente adotado em diversos protocolos. Suas aplicações principais incluem:
1. Troca de Chaves: É frequentemente usado para criptografar uma chave simétrica (mais rápida) para que dados grandes possam ser transmitidos de forma segura e eficiente (criptografia híbrida).
2. Assinatura Digital: Usado para provar a autenticidade e a integridade de uma mensagem.
3. Protocolos de Segurança: Base de protocolos de comunicação seguros, como HTTPS (navegação web segura) e SSH (acesso remoto seguro).
Limitações e o Futuro
Apesar de sua solidez matemática e maturidade (45+ anos de análise), o RSA apresenta limitações:
• Performance: É significativamente lento (cerca de 1000 vezes mais lento que algoritmos simétricos como o AES).
• Ameaça Quântica: O Algoritmo de Shor (1994) é capaz de quebrar o RSA em tempo polinomial, caso um computador quântico de grande escala seja implementado. Por isso, há um esforço contínuo para desenvolver criptografias pós-quânticas.
