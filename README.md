<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wizualny Pomocnik Kostki Rubika</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #1e1e24;
            color: #fff;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            margin: 0;
        }
        h1 { color: #fca311; }
        .container {
            display: flex;
            flex-direction: column;
            align-items: center;
            background: #2a2a35;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 8px 16px rgba(0,0,0,0.5);
            max-width: 600px;
        }
        .face-grid {
            display: grid;
            grid-template-columns: repeat(3, 50px);
            grid-template-rows: repeat(3, 50px);
            gap: 4px;
            background: #000;
            padding: 4px;
            border-radius: 6px;
            margin: 10px;
        }
        .sticker {
            width: 50px;
            height: 50px;
            border-radius: 4px;
            box-shadow: inset 0 0 5px rgba(0,0,0,0.5);
            transition: background-color 0.3s;
        }
        /* Kolory */
        .w { background-color: #ffffff; } /* Biały */
        .y { background-color: #ffd500; } /* Żółty */
        .r { background-color: #c41e3a; } /* Czerwony */
        .o { background-color: #ff5800; } /* Pomarańczowy */
        .b { background-color: #0051ba; } /* Niebieski */
        .g { background-color: #009e60; } /* Zielony */
        .x { background-color: #555; } /* Szary (nieistotny) */
        
        .cube-net {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            margin-bottom: 20px;
        }
        .controls {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
            background-color: #fca311;
            border: none;
            border-radius: 6px;
            font-weight: bold;
            color: #1e1e24;
            transition: transform 0.1s;
        }
        button:hover { background-color: #ffb733; }
        button:active { transform: scale(0.95); }
        .step-info {
            text-align: center;
            font-size: 18px;
            min-height: 80px;
            margin-bottom: 10px;
        }
        .highlight { color: #fca311; font-weight: bold; }
        .arrow { font-size: 24px; color: #fca311; }
    </style>
</head>
<body>

    <h1>Krok 2: Druga Warstwa</h1>
    <p>Trzymaj białą ścianę na dole. Patrz na żółtą ścianę (górę).</p>
    
    <div class="container">
        <div class="step-info" id="step-description">
            Kliknij "Następny krok", aby zobaczyć instrukcję.
        </div>

        <!-- Tutaj będzie rysowana siatka kostki -->
        <div class="cube-net" id="cube-display"></div>

        <div class="controls">
            <button onclick="prevStep()">Wstecz</button>
            <button onclick="nextStep()">Następny krok</button>
        </div>
    </div>

    <script>
        // Definiujemy kroki dla środkowej warstwy
        // Używamy skrótów: w=biały, y=żółty, r=czerwony, o=pomarańczowy, b=niebieski, g=zielony, x=szary (tło/nieistotne)
        const steps = [
            {
                desc: "Krok 1: Szukamy na górnej (żółtej) ścianie krawędzi, która NIE MA koloru żółtego. W tym przykładzie jest to krawędź <span class='highlight'>Czerwono-Niebieska</span>.",
                front: ['w','w','w','w','w','w','w','w','w'],
                top: ['x','r','x','x','x','x','x','x','x'], // Uproszczenie wizualne
                right: ['x','b','x','x','x','x','x','x','x'],
                highlight: 'top-right'
            },
            {
                desc: "Krok 2: Obracamy górną warstwę, aż kolor z boku (czerwony) <span class='highlight'>będzie pasował do środka ściany przedniej</span>.",
                front: ['w','w','w','w','w','w','w','w','w'],
                top: ['x','x','x','x','x','x','x','r','x'], 
                right: ['x','x','x','x','x','x','x','b','x'],
                highlight: 'front-top'
            },
            {
                desc: "Krok 3: Ponieważ niebieski musi iść w PRAWO, wykonujemy algorytm: <br><span class='highlight'>U  R  U'  R'  U'  F'  U  F</span>",
                front: ['w','w','w','w','w','w','w','w','w'],
                top: ['x','x','x','x','x','x','x','x','x'], 
                right: ['x','x','x','x','x','x','x','x','x'],
                highlight: 'none'
            },
            {
                desc: "Krawędź wskoczyła na swoje miejsce! Powtarzamy ten proces dla wszystkich 4 krawędzi drugiej warstwy. <br><br>Jeśli na górze nie ma już dobrych krawędzi, wyjmij złą krawędź ze środka tym samym algorytmem.",
                front: ['w','w','w','w','w','w','w','w','w'],
                top: ['x','x','x','x','x','x','x','x','x'], 
                right: ['x','x','x','x','b','x','x','x','x'],
                highlight: 'none'
            }
        ];

        let currentStep = 0;

        // Funkcja generująca planszę
        function drawCube(step) {
            const display = document.getElementById('cube-display');
            display.innerHTML = ''; // Czyścimy

            // Funkcja pomocnicza do rysowania jednej ściany
            function createFace(colors, label) {
                const faceDiv = document.createElement('div');
                faceDiv.className = 'face-grid';
                colors.forEach(c => {
                    const sticker = document.createElement('div');
                    sticker.className = 'sticker ' + c;
                    faceDiv.appendChild(sticker);
                });
                return faceDiv;
            }

            // Rysujemy uproszczoną siatkę: Środek (Front), Góra (Top), Prawy (Right)
            // W prawdziwej siatce bylibyśmy dokładniejsi, ale to wystarczy do zobrazowania ruchu.
            
            // Ściana przednia (z białą warstwą na dole)
            display.appendChild(createFace(step.front, 'Front'));
            
            // Ściana górna (Żółta)
            display.appendChild(createFace(step.top, 'Top'));
            
            // Ściana prawa
            display.appendChild(createFace(step.right, 'Right'));

            // Aktualizacja tekstu
            document.getElementById('step-description').innerHTML = step.desc;
        }

        function nextStep() {
            if (currentStep < steps.length - 1) {
                currentStep++;
                drawCube(steps[currentStep]);
            }
        }

        function prevStep() {
            if (currentStep > 0) {
                currentStep--;
                drawCube(steps[currentStep]);
            }
        }

        // Inicjalizacja
        drawCube(steps[0]);
    </script>
</body>
</html>
