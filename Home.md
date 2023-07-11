<!DOCTYPE html>
<html>
<head>
    <title>RumBooster - Terminal</title>
    <style>
        /* Stylizacja terminala */
        #terminal {
            background-color: black;
            color: lime;
            font-family: monospace;
            padding: 10px;
            width: 800px;
            height: 400px;
            overflow-y: auto;
        }
    </style>
</head>
<body>
    <h1>RumBooster</h1>
    <h2>Terminal</h2>

    <div id="terminal"></div>

    <script>
        // Funkcja do wyświetlania komunikatów w terminalu
        function displayMessage(message) {
            var terminal = document.getElementById('terminal');
            terminal.innerHTML += '<p>' + message + '</p>';
            terminal.scrollTop = terminal.scrollHeight;
        }

        // Obsługa zdarzenia wciskania klawiszy w terminalu
        function handleKeyPress(event) {
            if (event.key === 'Enter') {
                var input = event.target.value;
                event.target.value = '';

                // Wywołanie funkcji odpowiedzialnej za przetwarzanie komendy
                processCommand(input);
            }
        }

        // Funkcja przetwarzająca komendy
        function processCommand(command) {
            // Tu możesz zaimplementować logikę przetwarzania komend

            // Przykładowa logika - wyświetlanie wpisanej komendy
            displayMessage('> ' + command);
        }

        // Obsługa zdarzenia wciskania klawiszy w inpucie
        document.getElementById('terminal').addEventListener('keydown', handleKeyPress);
    </script>
</body>
</html>

