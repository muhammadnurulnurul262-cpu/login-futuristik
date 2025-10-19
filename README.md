# login-futuristik
This is my personal project. I’m not too worried about mistakes—feel free to fix issues or develop it further yourself.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Futuristic Login</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #0f0f23, #1a1a2e, #16213e);
            color: #fff;
            overflow: hidden;
            position: relative;
            transition: background 0.3s ease; /* For dark mode toggle */
        }

        /* Dark mode styles */
        body.dark-mode {
            background: linear-gradient(135deg, #000000, #1a1a1a, #2e2e2e);
        }

        /* Futuristic grid background */
        .grid-background {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(rgba(0, 255, 255, 0.1) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 255, 255, 0.1) 1px, transparent 1px);
            background-size: 50px 50px;
            animation: gridMove 20s linear infinite;
            z-index: 0;
        }

        @keyframes gridMove {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        /* Animated background particles */
        .particles {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .particle {
            position: absolute;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            animation: float 8s infinite linear; /* Slower for better performance */
        }

        @keyframes float {
            0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-100vh) rotate(360deg); opacity: 0; }
        }

        .container {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            position: relative;
            z-index: 2;
        }

        .login-box {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 15px;
            padding: 40px;
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
            animation: fadeIn 1s ease-in-out;
            width: 350px;
            text-align: center;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        h2 {
            margin-bottom: 30px;
            font-size: 2em;
            text-shadow: 0 0 10px #00ffff;
        }

        .input-group {
            margin-bottom: 20px;
            position: relative;
        }

        input {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.1);
            color: #fff;
            font-size: 1em;
            outline: none;
            transition: all 0.3s ease;
        }

        input::placeholder {
            color: rgba(255, 255, 255, 0.7);
            /* Removed aggressive typing animation for better UX */
        }

        input:focus {
            box-shadow: 0 0 10px #00ffff;
            background: rgba(255, 255, 255, 0.2);
        }

        .password-toggle {
            position: absolute;
            right: 15px;
            top: 50%;
            transform: translateY(-50%);
            cursor: pointer;
            color: rgba(255, 255, 255, 0.7);
            transition: color 0.3s ease;
        }

        .password-toggle:hover {
            color: #00ffff;
        }

        .checkbox-group {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
            font-size: 0.9em;
        }

        .checkbox-group input {
            margin-right: 10px;
            width: auto;
        }

        button {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 10px;
            background: linear-gradient(45deg, #00ffff, #ff00ff);
            color: #fff;
            font-size: 1em;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
            position: relative;
        }

        button:hover {
            transform: scale(1.05);
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.8);
        }

        button:disabled {
            cursor: not-allowed;
            opacity: 0.6;
        }

        .spinner {
            display: none;
            width: 20px;
            height: 20px;
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-top: 2px solid #fff;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin: 0 auto;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .error {
            color: #ff6b6b;
            font-size: 0.9em;
            margin-top: 10px;
            display: none;
        }

        .social-login {
            margin-top: 20px;
        }

        .social-btn {
            width: 100%;
            padding: 10px;
            margin: 5px 0;
            border: none;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.1);
            color: #fff;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .social-btn:hover {
            background: rgba(255, 255, 255, 0.2);
        }

        .forgot {
            margin-top: 20px;
            font-size: 0.9em;
            color: rgba(255, 255, 255, 0.7);
            cursor: pointer;
            transition: color 0.3s ease;
        }

        .forgot:hover {
            color: #00ffff;
        }

        .dark-mode-toggle {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.1);
            border: none;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            cursor: pointer;
            color: #fff;
            font-size: 1.2em;
            transition: all 0.3s ease;
        }

        .dark-mode-toggle:hover {
            background: rgba(255, 255, 255, 0.2);
        }

        /* Responsive */
        @media (max-width: 400px) {
            .login-box {
                width: 90%;
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <button class="dark-mode-toggle" onclick="toggleDarkMode()">🌙</button>
    <div class="grid-background"></div>
    <div class="particles" id="particles"></div>
    <div class="container">
        <div class="login-box">
            <h2>Future Login</h2>
            <form id="loginForm" role="form" aria-labelledby="login-heading">
                <div class="input-group">
                    <label for="username" class="sr-only">Username or Email</label>
                    <input type="text" id="username" placeholder="Username or Email" required aria-describedby="username-error">
                </div>
                <div class="input-group">
                    <label for="password" class="sr-only">Password</label>
                    <input type="password" id="password" placeholder="Password" required aria-describedby="password-error">
                    <span class="password-toggle" onclick="togglePassword()" aria-label="Toggle password visibility">👁️</span>
                </div>
                <div class="checkbox-group">
                    <input type="checkbox" id="remember" aria-describedby="remember-label">
                    <label for="remember" id="remember-label">Remember Me</label>
                </div>
                <button type="submit" id="loginBtn">
                    <div class="spinner" id="spinner"></div>
                    <span id="buttonText">Login</span>
                </button>
                <div class="error" id="errorMsg" role="alert"></div>
            </form>
            <div class="social-login">
                <button class="social-btn" onclick="socialLogin('Google')">Login with Google</button>
                <button class="social-btn" onclick="socialLogin('Facebook')">Login with Facebook</button>
            </div>
            <div class="forgot" onclick="forgotPassword()">Forgot Password?</div>
        </div>
    </div>

    <script>
        // Generate random particles (optimized for performance)
        function createParticles() {
            const particlesContainer = document.getElementById('particles');
            const numParticles = Math.min(30, window.innerWidth / 20); // Fewer particles on smaller screens
            for (let i = 0; i < numParticles; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.width = Math.random() * 5 + 2 + 'px';
                particle.style.height = particle.style.width;
                particle.style.animationDelay = Math.random() * 8 + 's';
                particlesContainer.appendChild(particle);
            }
        }

        // Toggle password visibility
        function togglePassword() {
            const passwordInput = document.getElementById('password');
            const toggleIcon = document.querySelector('.password-toggle');
            if (passwordInput.type === 'password') {
                passwordInput.type = 'text';
                toggleIcon.textContent = '🙈';
            } else {
                passwordInput.type = 'password';
                toggleIcon.textContent = '👁️';
            }
        }

        // Toggle dark mode
        function toggleDarkMode() {
            document.body.classList.toggle('dark-mode');
            const toggleBtn = document.querySelector('.dark-mode-toggle');
            toggleBtn.textContent = document.body.classList.contains('dark-mode') ? '☀️' : '🌙';
        }

        // Social login simulation
        function socialLogin(provider) {
            alert(`Redirecting to ${provider} login... (Demo only)`);
            // In real app, redirect to OAuth URL
        }

        // Forgot password simulation
        function forgotPassword() {
            const email = prompt('Enter your email to reset password:');
            if (email) {
                alert(`Reset link sent to ${email}! (Demo only)`);
            }
        }

        // Form validation and animation
        document.getElementById('loginForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const username = document.getElementById('username').value.trim();
            const password = document.getElementById('password').value;
            const errorMsg = document.getElementById('errorMsg');
            const button = document.getElementById('loginBtn');
            const spinner = document.getElementById('spinner');
            const buttonText = document.getElementById('buttonText');

            // Reset error
            errorMsg.style.display = 'none';
            errorMsg.textContent = '';

            // Basic sanitization (demo)
            if (!username || !password) {
                errorMsg.textContent = 'Please fill in all fields.';
                errorMsg.style.display = 'block';
                return;
            }
            if (username.includes('<') || username.includes('>')) {
                errorMsg.textContent = 'Invalid username.';
                errorMsg.style.display = 'block';
                return;
            }
            if (password.length < 6) {
                errorMsg.textContent = 'Password must be at least 6 characters.';
                errorMsg.style.display = 'block';
                return;
            }

            // Simulate login process (with fake validation)
            button.disabled = true;
            spinner.style.display = 'inline-block';
            buttonText.textContent = 'Logging in...';
            button.style.background = 'linear-gradient(45deg, #00ff00, #00ffff)';

            setTimeout(() => {
                // Fake check: only "admin" / "password123" succeeds
                if (username === 'admin' && password === 'password123') {
                    alert('Login successful! (Demo)');
                    // Simulate remember me (use sessionStorage for demo security)
                    if (document.getElementById('remember').checked) {
                        sessionStorage.setItem('rememberedUser', username);
                    }
                } else {
                    errorMsg.textContent = 'Invalid username or password.';
                    errorMsg.style.display = 'block';
                }
                // Reset button
                button.disabled = false;
                spinner.style.display = 'none';
                buttonText.textContent = 'Login';
                button.style.background = 'linear-gradient(45deg, #00ffff, #ff00ff)';
            }, 3000);
        });

        // Initialize particles on load
        window.onload = createParticles;
    </script>
</body>
</html>
