# Lab-Project---Gerenciando-Inst-ncias-EC2-na-AWS

☁️ O que são instâncias EC2?

Pensa numa instância EC2 como se fosse um computador que você liga dentro da AWS.
Só que ele não tá na sua casa, e sim nos datacenters da Amazon.
Você escolhe:
o sistema operacional (Linux, Windows, Mac, etc.),
a memória,
o processador,
e quanto tempo vai deixar ligado.
É tipo alugar um computador potente sem precisar comprar.

⚙️ Tipos de instâncias EC2:

Cada tipo serve pra uma necessidade diferente. Exemplos:
t2.micro, t3.micro (gerais) → baratinhas, boas pra testes e estudos.
Instâncias de computação (C) → mais processador, boas pra cálculos pesados.
Instâncias de memória (R, X) → cheias de RAM, boas pra banco de dados.
Instâncias de GPU (P, G) → indicadas pra inteligência artificial, jogos, vídeo.
Instâncias otimizadas para storage (I, D) → boas pra lidar com muitos dados rápidos.
É como escolher um carro: pode ser popular, SUV, caminhão ou esportivo — depende do que você vai fazer. 🚗🚙🚛🏎️

💰 Otimização de recursos:

Ninguém quer gastar à toa, né? Então a ideia é:
Ligar a instância só quando precisar (desligar em horários ociosos).
Escolher o tipo certo → não usar um “caminhão” se você só precisa de uma “moto”.
Auto Scaling → a AWS liga mais máquinas quando tem muita demanda e desliga quando não precisa.
Spot Instances → são instâncias mais baratas (tipo promoção), mas podem ser encerradas pela AWS a qualquer momento.

💾 O que é EBS?

O EBS (Elastic Block Store) é como o HD do seu computador.
Ele guarda os dados que a instância precisa pra rodar.
Mesmo que você desligue a instância, os dados continuam salvos no EBS.
Se der problema, você pode tirar um snapshot (foto/backup) do disco e restaurar depois.

📦 O que é S3?
O S3 (Simple Storage Service) é como um pen drive gigante na nuvem.
Serve pra guardar arquivos de todo tipo: fotos, vídeos, PDFs, backups, etc.
É organizado em “buckets” (baldes virtuais).
Muito usado porque é barato, seguro e acessível de qualquer lugar.

👉 Resumindo bem simples:
EC2 = computador alugado na nuvem.
EBS = HD desse computador.
S3 = pendrive/caixa na nuvem pra guardar arquivos.
Tipos de instância = cada “modelo de computador” com força diferente.
Otimização = usar só o que precisa pra não gastar dinheiro à toa.


<img width="611" height="556" alt="Desafio Instância EC2 drawio" src="https://github.com/user-attachments/assets/f74ac3e8-46fb-47d1-8a29-a3909ab1900c" />
<img width="684" height="356" alt="Desafio Instância EC2-Page-2 drawio" src="https://github.com/user-attachments/assets/3f52bf2f-2715-4257-a4a5-990e740d1cdf" />


