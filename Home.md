<!DOCTYPE html>
<html>
<head>
    <title>Mój Projekt z Terminalem na GitHub</title>
    <style>
        body {
            font-family: Consolas, monospace;
            margin: 0;
            padding: 20px;
            background-color: #000;
            color: #0f0;
        }

        #terminal {
            width: 100%;
            height: 400px;
            background-color: #000;
            padding: 10px;
            overflow-y: auto;
        }

        #terminal p {
            margin: 0;
            line-height: 1.5;
        }

        #input-container {
            display: flex;
            align-items: center;
        }

        #input {
            flex: 1;
            background-color: transparent;
            border: none;
            color: #0f0;
            font-family: Consolas, monospace;
            font-size: 16px;
            outline: none;
        }
    </style>
</head>
<body>
    <h1>Mój Projekt z Terminalem na GitHub</h1>
    <div id="terminal"></div>
    <div id="input-container">
        <p>$</p>
        <input type="text" id="input" autofocus>
    </div>

    <script>
        const terminal = document.getElementById('terminal');
        const input = document.getElementById('input');

        // Funkcja do wyświetlania komunikatów w terminalu
        function displayMessage(message) {
            const paragraph = document.createElement('p');
            paragraph.textContent = message;
            terminal.appendChild(paragraph);
            terminal.scrollTop = terminal.scrollHeight;
        }

        // Obsługa zdarzenia wciskania klawiszy w inpucie
        input.addEventListener('keydown', function(event) {
            if (event.key === 'Enter') {
                event.preventDefault();

                const command = input.value;
                input.value = '';

                displayMessage('$ ' + command);
                // Tutaj możesz dodać kod do przetwarzania komendy
            }
        });

        // Przykładowe komunikaty terminala
        displayMessage('Witaj w moim projekcie z terminalem!');
        displayMessage('Możesz wpisywać komendy poniżej i naciskać Enter.');

    </script>
</body>
</html>
