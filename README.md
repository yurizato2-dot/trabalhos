<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login Premium VIP</title>
    <!-- Fonte bonitona e Ícones -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link href='https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css' rel='stylesheet'>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    
    <div class="wrapper">
        <div class="login-box">
            <form action="">
                <h2>Bem-vindo de volta!</h2>
                
                <!-- Caixa do Usuário com ícone -->
                <div class="input-box">
                    <input type="text" placeholder="Usuário ou E-mail" required>
                    <i class='bx bxs-user'></i>
                </div>
                
                <!-- Caixa da Senha com cadeado e o olhinho -->
                <div class="input-box">
                    <input type="password" id="senha" placeholder="Senha" required>
                    <!-- O olhinho que mostra/esconde a senha -->
                    <i class='bx bx-show toggle-senha' id="olinho"></i>
                    <i class='bx bxs-lock-alt'></i>
                </div>
                
                <div class="lembrar-esqueci">
                    <label><input type="checkbox"> Lembrar de mim</label>
                    <a href="#">Esqueceu a senha?</a>
                </div>
                
                <!-- Botão com o truque do clique -->
                <button type="button" class="btn" onclick="simularLogin()">Entrar <i class='bx bx-log-in' ></i></button>
                
                <!-- Login com Redes Sociais -->
                <div class="social-login">
                    <p>Ou entre com</p>
                    <div class="social-icons">
                        <a href="#"><i class='bx bxl-google'></i></a>
                        <a href="#"><i class='bx bxl-apple'></i></a>
                        <a href="#"><i class='bx bxl-github'></i></a>
                    </div>
                </div>

                <div class="register-link">
                    <p>Ainda não tem conta? <a href="#">Cadastre-se</a></p>
                </div>
            </form>
        </div>
    </div>

    <!-- O MÚSCULO DO SITE (JavaScript mágico que faz o botão funcionar) -->
    <script>
        // Truque para o olhinho da senha funcionar
        const senhaInput = document.getElementById('senha');
        const olinho = document.getElementById('olinho');

        olinho.addEventListener('click', function() {
            if(senhaInput.type === 'password') {
                senhaInput.type = 'text';
                olinho.classList.replace('bx-show', 'bx-hide');
            } else {
                senhaInput.type = 'password';
                olinho.classList.replace('bx-hide', 'bx-show');
            }
        });

        // Truque para o botão girar e simular que logou
        function simularLogin() {
            const btn = document.querySelector('.btn');
            // Muda o botão para "Carregando"
            btn.innerHTML = "<i class='bx bx-loader-alt bx-spin'></i> Carregando...";
            
            // Espera 2 segundos e dá a mensagem de sucesso
            setTimeout(() => {
                btn.innerHTML = "Logado com sucesso! <i class='bx bx-check'></i>";
                btn.style.background = "#28a745"; // Fica Verde!
                btn.style.color = "#fff";
                btn.style.boxShadow = "0 0 15px rgba(40, 167, 69, 0.5)";
            }, 2000);
        }
    </script>
</body>
</html>
