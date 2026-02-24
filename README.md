<!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
  
  <style>
  body {
    margin: 0;
    background-color: rgb(80, 80, 80); 
  }

  .container {
    display: flex;
    width: 100%;
    min-height: 100vh;
    background: linear-gradient(30deg, #e74242, #098b1b);
    gap: 70px;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-around;
    padding: 20px; /* Espaço para não colarem na borda */
    box-sizing: border-box;
  }

  .item {
    width: 120px; /* Aumentei um pouco para caber nomes maiores */
    height: 120px;
    background: linear-gradient(0deg, rgb(247, 213, 101), rgb(19, 17, 17));
    box-shadow: #09130a 0px 10px 20px;
    border-radius: 15%;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: 0.3s;
    position: relative;
  }

  .item:hover {
    animation: pulsar 1s infinite;
    z-index: 10;
    cursor: pointer;
  }

  @keyframes pulsar {
    0% { transform: scale(1); }
    50% { transform: scale(1.2); } /* 1.6 era muito grande, 1.2 fica mais elegante! */
    100% { transform: scale(1); }
  }

  a {
    color: rgb(206, 206, 206);
    text-decoration: none;
    font-family: sans-serif;
    font-weight: bold;
  }
</style>
   
   <div class="container">  

   <a href="https://github.com/user-attachments/assets/ca7700ed-bf49-48a0-8d12-a3606ab44b56"><div class="item">Maria</div></a>
   <a href="https://github.com/user-attachments/assets/d690c791-814f-48e0-ba0d-cefd49211a5f"><div class="item">Duda</div></a>
   <a href="https://github.com/user-attachments/assets/25576f7a-503d-443a-a39f-ef50f0ea833e"><div class="item">Davi</div></a>
   <a href="javascript:void(0)" onclick="pedirSenha()"><div class="item">Caio</div></a>
   <a href="https://github.com/user-attachments/assets/c63eea2d-ee5d-4874-9d38-aa83138b67ef"><div class="item">Gabriel</div></a>
   <a href="https://github.com/user-attachments/assets/46e6e273-2129-4474-8ecb-8e2f3c506a44"><div class="item">Matos</div></a>
   <a href="https://github.com/user-attachments/assets/9b6dc5c8-2d3f-4e08-9de4-ab901e28e9cc"><div class="item">Castelo</div></a>
   <a href="https://github.com/user-attachments/assets/9ba723a9-cad6-43fa-b404-36918c50b450"><div class="item">Iago</div></a>
   <a href="https://github.com/user-attachments/assets/61ceb2e3-5cd6-4a5f-9d77-32845d2fd8dd"><div class="item">Giulia</div></a>

   <script>
    var tentativas = 0;
    function pedirSenha() {
        var senha = prompt("coloca a senha pra ver a foto do caio, vai ser facil tbm não fds");
        if (senha === "1085") {
            alert("Senha correta! Redirecionando...");
            window.location.href =
             "https://github.com/user-attachments/assets/60343b96-915c-4177-bde8-2f5e2082c5f8";
              // Redireciona para a página de Caio
        } else {
            tentativas=tentativas+1;
            if (tentativas >= 3) {
                alert("senha incorreta!\n\nDICA:\nnumero de seguidores do #### no instagram");    
            } else {
                alert("ERROU! se tu ficar tentando ai, vai aparecer a dica, confia");

              
            }
           
        }
    }
   
   </script>
   
</body>

</html>
