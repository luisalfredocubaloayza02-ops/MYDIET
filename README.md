# MYDIET
CALCULADORA MENU DIETA - PRESUPUESTO PARA COMIDA SEMANAL
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Plan de Alimentación y Compra - Luis</title>
    <style>
        :root {
            --primary: #2E5A44; /* Natural Forest Green */
            --primary-light: #EAF2EE;
            --secondary: #1F497D; /* Soft Slate Blue */
            --bg: #F9FBFA;
            --card-bg: #FFFFFF;
            --text: #2C3E50;
            --text-light: #7F8C8D;
            --border: #E0E6ED;
            --shadow: 0 4px 6px rgba(0,0,0,0.05);
            --accent: #D4AC0D;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 20px;
            line-height: 1.6;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
            padding: 20px 0;
            border-bottom: 2px solid var(--primary-light);
        }

        header h1 {
            color: var(--primary);
            margin: 0 0 10px 0;
            font-weight: 700;
            font-size: 2rem;
        }

        header p {
            color: var(--text-light);
            margin: 0;
            font-size: 1.1rem;
        }

        .grid-budget {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .card-budget {
            background-color: var(--card-bg);
            padding: 20px;
            border-radius: 12px;
            box-shadow: var(--shadow);
            border-left: 5px solid var(--primary);
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            align-items: center;
        }

        .card-budget.emergency {
            border-left-color: var(--accent);
        }

        .card-budget.total {
            border-left-color: var(--secondary);
        }

        .card-budget h3 {
            margin: 0 0 10px 0;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--text-light);
        }

        .card-budget .amount {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--text);
        }

        .emergency-input-container {
            margin-top: 10px;
            font-size: 0.85rem;
            color: var(--text-light);
        }

        .emergency-input-container input {
            width: 70px;
            padding: 4px 6px;
            border: 1px solid var(--border);
            border-radius: 4px;
            text-align: center;
            font-weight: bold;
            color: var(--text);
            outline: none;
        }

        h2 {
            color: var(--primary);
            border-bottom: 2px solid var(--primary-light);
            padding-bottom: 8px;
            margin-top: 40px;
            margin-bottom: 20px;
            font-size: 1.5rem;
        }

        /* Menu Styles */
        .menu-table-wrapper {
            overflow-x: auto;
            background: var(--card-bg);
            border-radius: 12px;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th {
            background-color: var(--primary);
            color: white;
            padding: 15px;
            font-weight: 600;
            font-size: 0.95rem;
        }

        td {
            padding: 15px;
            border-bottom: 1px solid var(--border);
            font-size: 0.95rem;
            vertical-align: top;
        }

        tr:last-child td {
            border-bottom: none;
        }

        tr:nth-child(even) {
            background-color: #FDFEFE;
        }

        .day-badge {
            background-color: var(--primary-light);
            color: var(--primary);
            padding: 4px 8px;
            border-radius: 6px;
            font-weight: bold;
            font-size: 0.85rem;
            display: inline-block;
        }

        /* Shopping List Styles */
        .shopping-section {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            box-shadow: var(--shadow);
        }

        .list-group {
            margin-bottom: 25px;
        }

        .list-group h3 {
            color: var(--secondary);
            font-size: 1.1rem;
            margin-bottom: 15px;
            border-left: 3px solid var(--secondary);
            padding-left: 10px;
        }

        .shopping-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 10px 0;
            border-bottom: 1px dashed var(--border);
        }

        .shopping-item:last-child {
            border-bottom: none;
        }

        .item-left {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .item-checkbox {
            width: 18px;
            height: 18px;
            accent-color: var(--primary);
            cursor: pointer;
        }

        .item-name {
            font-weight: 500;
        }

        .item-qty {
            font-size: 0.85rem;
            color: var(--text-light);
            margin-left: 8px;
        }

        .item-price-input {
            width: 70px;
            padding: 5px;
            border: 1px solid var(--border);
            border-radius: 6px;
            text-align: right;
            font-family: inherit;
            font-weight: bold;
            color: var(--text);
            outline: none;
            transition: border-color 0.2s;
        }

        .item-price-input:focus {
            border-color: var(--primary);
        }

        .price-container {
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .star-adj {
            color: var(--primary);
            font-weight: bold;
        }

        /* Botón de reinicio */
        .reset-btn-container {
            text-align: center;
            margin-top: 30px;
        }

        .reset-btn {
            background-color: #c0392b;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 6px;
            font-size: 0.95rem;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.2s;
            box-shadow: var(--shadow);
        }

        .reset-btn:hover {
            background-color: #a93226;
        }

        @media (max-width: 768px) {
            table, thead, tbody, th, td, tr {
                display: block;
            }
            thead tr {
                position: absolute;
                top: -9999px;
                left: -9999px;
            }
            tr {
                border: 1px solid var(--border);
                margin-bottom: 15px;
                border-radius: 8px;
                padding: 10px;
                background: white;
            }
            td {
                border: none;
                border-bottom: 1px solid #f1f1f1;
                position: relative;
                padding-left: 35%;
                text-align: left;
            }
            td:last-child {
                border-bottom: none;
            }
            td:before {
                position: absolute;
                top: 15px;
                left: 15px;
                width: 30%;
                padding-right: 10px;
                white-space: nowrap;
                font-weight: bold;
                color: var(--primary);
            }
            td:nth-of-type(1):before { content: "Día"; }
            td:nth-of-type(2):before { content: "Desayuno"; }
            td:nth-of-type(3):before { content: "Almuerzo"; }
            td:nth-of-type(4):before { content: "Cena"; }
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Planificación Semanal & Lista Consum</h1>
        <p>Martes a Domingo • Enfoque Balanceado para Luis</p>
    </header>

    <!-- Resumen de Presupuesto -->
    <div class="grid-budget">
        <div class="card-budget">
            <h3>Presupuesto Restante</h3>
            <div class="amount" id="budget-remaining">150.00 €</div>
        </div>
        <div class="card-budget emergency">
            <h3>Fondo Emergencia (Finde)</h3>
            <div class="amount" id="emergency-balance">50.00 €</div>
            <div class="emergency-input-container">
                Gasto: <input type="number" id="emergency-spent" value="0.00" min="0" step="0.01" oninput="calculateBudget()"> €
            </div>
        </div>
        <div class="card-budget total">
            <h3>Compra Consum Real</h3>
            <div class="amount" id="shopping-total">0.00 €</div>
        </div>
    </div>

    <!-- Menú Semanal -->
    <h2>🗓️ Menú Diario (Martes - Domingo)</h2>
    <div class="menu-table-wrapper">
        <table>
            <thead>
                <tr>
                    <th style="width: 15%">Día</th>
                    <th style="width: 25%">Desayuno</th>
                    <th style="width: 30%">Almuerzo (Mediodía)</th>
                    <th style="width: 30%">Cena (Noche)</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><span class="day-badge">MARTES</span></td>
                    <td>Café negro sin azúcar + 1 tostada de pan integral con un chorrito de aceite de oliva <span class="star-adj">🌟</span></td>
                    <td>Bistec de ternera a la plancha, ensalada verde grande y una porción de fresas o arándanos.</td>
                    <td>Jamón cocido de calidad (>85% carne) acompañado de unas rodajas de tomate con orégano <span class="star-adj">🌟</span>.</td>
                </tr>
                <tr>
                    <td><span class="day-badge">MIÉRCOLES</span></td>
                    <td>Café negro sin azúcar + 1 tostada de pan integral.</td>
                    <td>2 huevos cocidos con ensalada de judías verdes (vainitas) y tomate crudo.</td>
                    <td>Jamón cocido y ensalada verde variada con adrezo de limón.</td>
                </tr>
                <tr>
                    <td><span class="day-badge">JUEVES</span></td>
                    <td>Café negro sin azúcar + 1 tostada de pan integral.</td>
                    <td>1 huevo cocido, zanahoria rallada o al vapor y unas lonchas de queso Edam.</td>
                    <td>Ensalada de frutas (fresas, arándanos) con yogur natural griego ligero <span class="star-adj">🌟</span>.</td>
                </tr>
                <tr>
                    <td><span class="day-badge">VIERNES</span></td>
                    <td>Zanahoria rallada con limón y café negro.</td>
                    <td>Pescado blanco (merluza) al horno/plancha con rodajas de tomate.</td>
                    <td>1 tostada de pan integral con una lata de atún al natural <span class="star-adj">🌟</span> y ensalada verde.</td>
                </tr>
                <tr>
                    <td><span class="day-badge">SÁBADO</span></td>
                    <td>Café negro sin azúcar + 1 tostada de pan integral.</td>
                    <td>Pollo a la plancha todo lo que desees con ensalada verde de base.</td>
                    <td>2 huevos cocidos y zanahorias baby al vapor.</td>
                </tr>
                <tr>
                    <td><span class="day-badge">DOMINGO</span></td>
                    <td>Té clásico con limón.</td>
                    <td>1 bistec de ternera a la parrilla y fruta de tu elección (fresas o papaya).</td>
                    <td><strong>Cena libre:</strong> Plato de pasta sola (tallarines o raviolis) con un chorrito de aceite de oliva y ensalada verde <span class="star-adj">🌟</span>.</td>
                </tr>
            </tbody>
        </table>
    </div>

    <!-- Lista de la Compra interactiva -->
    <h2>🛒 Lista Interactiva de la Compra (Consum)</h2>
    <div class="shopping-section">
        
        <!-- Proteínas -->
        <div class="list-group">
            <h3>Proteínas (Carnes, Pescados, Huevos y Lácteos)</h3>
            <div class="shopping-item" data-id="huevos">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Huevos camperos <span class="item-qty">(12 ud)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.95" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="pollo">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Pechugas de pollo fileteadas <span class="item-qty">(500g)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="3.80" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="bistec">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Bistec de ternera / Añojo <span class="item-qty">(2 filetes)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="5.00" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="jamon">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Jamón cocido extra >85% <span class="item-qty">(2 packs)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="3.80" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="merluza">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Filetes de merluza congelados <span class="item-qty">(500g)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="3.90" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="atun">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Atún al natural <span class="item-qty">(3 latas)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="2.30" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="edam">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Queso Edam en lonchas <span class="item-qty">(1 pack)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="2.10" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="griego">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Yogur griego natural ligero <span class="item-qty">(4 ud)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.30" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
        </div>

        <!-- Frutería -->
        <div class="list-group">
            <h3>Frutería y Verdulería</h3>
            <div class="shopping-item" data-id="espinacas">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Espinacas frescas en bolsa <span class="item-qty">(250g)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.10" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="ensalada">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Mezcla de ensalada verde / Brotes <span class="item-qty">(2 bolsas)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="2.00" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="tomates">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Tomates para ensalada <span class="item-qty">(Malla 1kg)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.80" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="zanahorias">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Zanahorias <span class="item-qty">(Bolsa 1kg)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="0.85" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="limones">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Limones <span class="item-qty">(Malla 500g)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.20" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="apio">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Apio fresco <span class="item-qty">(1 manojo)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.10" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="judias">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Judías verdes / Vainitas <span class="item-qty">(250g)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.40" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="fresas">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Fresas o Arándanos <span class="item-qty">(1 tarrina)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="2.30" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="papaya">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Papaya o Plátanos <span class="item-qty">(1-2 ud)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.50" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
        </div>

        <!-- Despensa -->
        <div class="list-group">
            <h3>Despensa</h3>
            <div class="shopping-item" data-id="pan">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Pan de molde 100% integral <span class="item-qty">(1 paquete)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="1.45" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
            <div class="shopping-item" data-id="pasta">
                <div class="item-left">
                    <input type="checkbox" class="item-checkbox" onchange="calculateBudget()">
                    <span class="item-name">Tallarines o Raviolis simples <span class="item-qty">(1 paquete)</span></span>
                </div>
                <div class="price-container">
                    <input type="number" class="item-price-input" value="0.90" step="0.01" min="0" oninput="calculateBudget()"><span> €</span>
                </div>
            </div>
        </div>

        <!-- Botón de Reinicio -->
        <div class="reset-btn-container">
            <button class="reset-btn" onclick="resetAll()">Reiniciar Semana</button>
        </div>

    </div>
</div>

<script>
    // Valores predeterminados para la restauración
    const defaultPrices = {
        "huevos": 1.95, "pollo": 3.80, "bistec": 5.00, "jamon": 3.80, "merluza": 3.90,
        "atun": 2.30, "edam": 2.10, "griego": 1.30, "espinacas": 1.10, "ensalada": 2.00,
        "tomates": 1.80, "zanahorias": 0.85, "limones": 1.20, "apio": 1.10, "judias": 1.40,
        "fresas": 2.30, "papaya": 1.50, "pan": 1.45, "pasta": 0.90
    };

    function loadSavedData() {
        // Cargar gasto de emergencia
        const savedEmergencySpent = localStorage.getItem('emergencySpent');
        if (savedEmergencySpent !== null) {
            document.getElementById('emergency-spent').value = savedEmergencySpent;
        }

        // Cargar estado de la lista de la compra
        const items = document.querySelectorAll('.shopping-item');
        items.forEach(item => {
            const id = item.getAttribute('data-id');
            const checkbox = item.querySelector('.item-checkbox');
            const priceInput = item.querySelector('.item-price-input');

            // Cargar Checkbox
            const checkedState = localStorage.getItem(`chk_${id}`);
            if (checkedState !== null) {
                checkbox.checked = (checkedState === 'true');
            }

            // Cargar Precio
            const savedPrice = localStorage.getItem(`prc_${id}`);
            if (savedPrice !== null) {
                priceInput.value = savedPrice;
            }
        });
    }

    function calculateBudget() {
        const totalInitialBudget = 150.00;
        const initialEmergency = 50.00;

        // 1. Gasto de Emergencia
        const emergencySpentInput = document.getElementById('emergency-spent');
        let emergencySpent = parseFloat(emergencySpentInput.value) || 0;
        if (emergencySpent < 0) emergencySpent = 0;
        
        // Guardar el gasto de emergencia en localStorage
        localStorage.setItem('emergencySpent', emergencySpent);
        
        const emergencyRemaining = Math.max(0, initialEmergency - emergencySpent);
        document.getElementById('emergency-balance').innerText = emergencyRemaining.toFixed(2) + " €";

        // 2. Compra Real (Solo artículos marcados)
        let shoppingTotal = 0;
        const items = document.querySelectorAll('.shopping-item');
        
        items.forEach(item => {
            const id = item.getAttribute('data-id');
            const checkbox = item.querySelector('.item-checkbox');
            const priceInput = item.querySelector('.item-price-input');
            const price = parseFloat(priceInput.value) || 0;
            
            // Guardar estado del checkbox y precio individual
            localStorage.setItem(`chk_${id}`, checkbox.checked);
            localStorage.setItem(`prc_${id}`, priceInput.value);

            if (checkbox.checked) {
                shoppingTotal += price;
            }
        });

        document.getElementById('shopping-total').innerText = shoppingTotal.toFixed(2) + " €";

        // 3. Presupuesto General Restante (Presupuesto total - Compra real - Gasto de emergencia)
        const budgetRemaining = totalInitialBudget - shoppingTotal - emergencySpent;
        document.getElementById('budget-remaining').innerText = budgetRemaining.toFixed(2) + " €";
    }

    function resetAll() {
        if (confirm("¿Estás seguro de que deseas reiniciar la semana? Esto desmarcará todos los artículos, restablecerá los precios originales y el gasto de emergencia a 0.")) {
            // Restablecer gasto de emergencia
            document.getElementById('emergency-spent').value = "0.00";
            localStorage.setItem('emergencySpent', "0.00");

            // Restablecer lista de compra
            const items = document.querySelectorAll('.shopping-item');
            items.forEach(item => {
                const id = item.getAttribute('data-id');
                const checkbox = item.querySelector('.item-checkbox');
                const priceInput = item.querySelector('.item-price-input');

                checkbox.checked = false;
                priceInput.value = defaultPrices[id].toFixed(2);

                localStorage.setItem(`chk_${id}`, 'false');
                localStorage.setItem(`prc_${id}`, priceInput.value);
            });

            calculateBudget();
        }
    }

    // Al iniciar, cargar datos y luego calcular presupuestos
    window.onload = function() {
        loadSavedData();
        calculateBudget();
    };
</script>

</body>
</html>
