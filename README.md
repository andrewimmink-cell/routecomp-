<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NORDEN Voyage Cost Calculator</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            padding: 20px;
            min-height: 100vh;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: white;
            border-radius: 12px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #0f2557 0%, #1e3c72 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 28px;
            margin-bottom: 8px;
            font-weight: 600;
        }

        .header p {
            font-size: 14px;
            opacity: 0.9;
        }

        .content {
            padding: 30px;
        }

        .section {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 8px;
            margin-bottom: 25px;
        }

        .section-title {
            font-size: 18px;
            font-weight: 600;
            color: #1e3c72;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #1e3c72;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
        }

        .form-group label {
            font-size: 13px;
            font-weight: 600;
            color: #333;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .tooltip {
            cursor: help;
            color: #2196F3;
            font-size: 14px;
        }

        .form-group input {
            padding: 10px 12px;
            border: 2px solid #ddd;
            border-radius: 6px;
            font-size: 14px;
            transition: border-color 0.3s;
        }

        .form-group input:focus {
            outline: none;
            border-color: #1e3c72;
        }

        .form-group input:invalid {
            border-color: #f44336;
        }

        .unit {
            font-size: 11px;
            color: #666;
            margin-top: 3px;
        }

        .calculate-btn {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
            border: none;
            padding: 14px 32px;
            font-size: 16px;
            font-weight: 600;
            border-radius: 8px;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            margin-top: 10px;
        }

        .calculate-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(30, 60, 114, 0.3);
        }

        .calculate-btn:active {
            transform: translateY(0);
        }

        .results-section {
            display: none;
            margin-top: 30px;
        }

        .results-section.show {
            display: block;
        }

        .comparison-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .comparison-table th {
            background: #1e3c72;
            color: white;
            padding: 14px 12px;
            text-align: left;
            font-weight: 600;
            font-size: 13px;
        }

        .comparison-table td {
            padding: 12px;
            border-bottom: 1px solid #e0e0e0;
            font-size: 14px;
        }

        .comparison-table tr:hover {
            background: #f5f5f5;
        }

        .metric-label {
            font-weight: 600;
            color: #333;
        }

        .best-value {
            background: #e8f5e9 !important;
            font-weight: 600;
            color: #2e7d32;
        }

        .worst-value {
            background: #ffebee !important;
            color: #c62828;
        }

        .route-header {
            background: #e3f2fd;
            font-weight: 600;
            color: #1976d2;
        }

        .recommendation {
            padding: 20px;
            border-radius: 8px;
            margin: 15px 0;
            font-size: 15px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .recommendation.lowest-cost {
            background: #e8f5e9;
            border-left: 4px solid #4CAF50;
            color: #2e7d32;
        }

        .recommendation.fastest {
            background: #e3f2fd;
            border-left: 4px solid #2196F3;
            color: #1565c0;
        }

        .recommendation-icon {
            font-size: 24px;
        }

        .export-buttons {
            display: flex;
            gap: 10px;
            margin-top: 20px;
            flex-wrap: wrap;
        }

        .export-btn {
            padding: 10px 20px;
            border: 2px solid #1e3c72;
            background: white;
            color: #1e3c72;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }

        .export-btn:hover {
            background: #1e3c72;
            color: white;
        }

        .info-box {
            background: #e3f2fd;
            padding: 15px;
            border-radius: 6px;
            margin-bottom: 20px;
            font-size: 13px;
            line-height: 1.6;
        }

        .validation-error {
            color: #f44336;
            font-size: 12px;
            margin-top: 5px;
            display: none;
        }

        .validation-error.show {
            display: block;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>⚓ NORDEN ROUTE COMPARISON</h1>
            <p style="font-size: 12px; opacity: 0.9; margin-bottom: 8px;"><strong>Created by Andrew Immink</strong></p>
            <p>ECA vs Non-ECA Route Comparison | Bunker Cost & TCE Analysis</p>
        </div>

        <div class="content">
            <!-- Distance Input Section -->
            <div class="section">
                <div class="section-title">Route A - Primary Route</div>
                <div class="info-box">
                    Enter the total voyage distance and ECA breakdown for your primary route.
                </div>
                <div class="form-grid">
                    <div class="form-group">
                        <label>
                            Total Distance
                            <span class="tooltip" title="Total nautical miles for the complete voyage">ℹ️</span>
                        </label>
                        <input type="number" id="totalDistanceA" min="0" step="0.1" required>
                        <span class="unit">Nautical Miles (NM)</span>
                        <span class="validation-error" id="totalDistanceAError">Required</span>
                    </div>
                    <div class="form-group">
                        <label>
                            Distance Inside ECA
                            <span class="tooltip" title="Nautical miles traveled within Emission Control Areas">ℹ️</span>
                        </label>
                        <input type="number" id="ecaDistanceA" min="0" step="0.1" required>
                        <span class="unit">Nautical Miles (NM)</span>
                        <span class="validation-error" id="ecaDistanceAError">Required</span>
                    </div>
                    <div class="form-group">
                        <label>
                            Distance Outside ECA
                            <span class="tooltip" title="Nautical miles traveled outside ECA zones">ℹ️</span>
                        </label>
                        <input type="number" id="nonEcaDistanceA" min="0" step="0.1" readonly>
                        <span class="unit">Nautical Miles (NM) - Auto-calculated</span>
                    </div>
                </div>
            </div>

            <!-- Route B Input Section -->
            <div class="section">
                <div class="section-title">Route B - Alternative Route (ECA-Avoiding)</div>
                <div class="info-box">
                    Enter distances for an alternative route that minimizes or avoids ECA zones.
                </div>
                <div class="form-grid">
                    <div class="form-group">
                        <label>
                            Total Distance
                            <span class="tooltip" title="Total nautical miles for alternative route">ℹ️</span>
                        </label>
                        <input type="number" id="totalDistanceB" min="0" step="0.1" required>
                        <span class="unit">Nautical Miles (NM)</span>
                        <span class="validation-error" id="totalDistanceBError">Required</span>
                    </div>
                    <div class="form-group">
                        <label>
                            Distance Inside ECA
                            <span class="tooltip" title="Nautical miles traveled within ECA on alternative route">ℹ️</span>
                        </label>
                        <input type="number" id="ecaDistanceB" min="0" step="0.1" required>
                        <span class="unit">Nautical Miles (NM)</span>
                        <span class="validation-error" id="ecaDistanceBError">Required</span>
                    </div>
                    <div class="form-group">
                        <label>
                            Distance Outside ECA
                            <span class="tooltip" title="Nautical miles traveled outside ECA zones">ℹ️</span>
                        </label>
                        <input type="number" id="nonEcaDistanceB" min="0" step="0.1" readonly>
                        <span class="unit">Nautical Miles (NM) - Auto-calculated</span>
                    </div>
                </div>
            </div>

            <!-- Average Fuel Consumption Section -->
            <div class="section">
                <div class="section-title">Average Fuel Consumption</div>
                <div class="info-box">
                    Average consumption rate between VLSFO and MGO for the voyage.
                </div>
                <div class="form-grid">
                    <div class="form-group">
                        <label>
                            Average Consumption Rate
                            <span class="tooltip" title="Average fuel consumption across both VLSFO and MGO">ℹ️</span>
                        </label>
                        <input type="number" id="avgConsumption" value="45.0" min="10" max="250" step="0.1" required>
                        <span class="unit">MT/day</span>
                    </div>
                </div>
            </div>

            <!-- Vessel Speed Section -->
            <div class="section">
                <div class="section-title">Vessel Speed</div>
                <div class="form-grid">
                    <div class="form-group">
                        <label>
                            Speed
                            <span class="tooltip" title="Average vessel speed in knots">ℹ️</span>
                        </label>
                        <input type="number" id="speed" value="14.5" min="8" max="20" step="0.1" required>
                        <span class="unit">Knots (8-20 kts)</span>
                    </div>
                </div>
            </div>

            <!-- Bunker Prices Section -->
            <div class="section">
                <div class="section-title">Bunker Prices</div>
                <div class="form-grid">
                    <div class="form-group">
                        <label>
                            VLSFO Price
                            <span class="tooltip" title="Very Low Sulphur Fuel Oil price per metric ton">ℹ️</span>
                        </label>
                        <input type="number" id="vlsfoPrice" value="650" min="100" max="2000" step="1" required>
                        <span class="unit">USD/MT</span>
                    </div>
                    <div class="form-group">
                        <label>
                            MGO Price
                            <span class="tooltip" title="Marine Gas Oil price per metric ton">ℹ️</span>
                        </label>
                        <input type="number" id="mgoPrice" value="750" min="100" max="2000" step="1" required>
                        <span class="unit">USD/MT</span>
                    </div>
                </div>
            </div>

            <!-- US Authority Section -->
            <div class="section">
                <div class="section-title">US Authority</div>
                <div class="form-grid">
                    <div class="form-group">
                        <label>
                            TCE Rate
                            <span class="tooltip" title="Time Charter Equivalent rate - value per day of early arrival">ℹ️</span>
                        </label>
                        <input type="number" id="usAuthority" value="25000" min="0" max="100000" step="100" required>
                        <span class="unit">USD/day</span>
                    </div>
                </div>
            </div>

            <!-- Optional Costs Section -->
            <div class="section">
                <div class="section-title">Optional Costs (Canal Tolls, etc.)</div>
                <div class="form-grid">
                    <div class="form-group">
                        <label>
                            Additional Costs
                            <span class="tooltip" title="Canal tolls, port fees, or other fixed costs">ℹ️</span>
                        </label>
                        <input type="number" id="additionalCosts" value="0" min="0" step="100">
                        <span class="unit">USD</span>
                    </div>
                </div>
            </div>

            <button class="calculate-btn" onclick="calculateVoyage()">Compare Routes</button>

            <!-- Results Section -->
            <div class="results-section" id="resultsSection">
                <div class="section">
                    <div class="section-title">Voyage Analysis Results</div>
                    
                    <div id="recommendations"></div>

                    <table class="comparison-table">
                        <thead>
                            <tr>
                                <th>Metric</th>
                                <th>Route A</th>
                                <th>Route B</th>
                            </tr>
                        </thead>
                        <tbody id="resultsTableBody">
                        </tbody>
                    </table>

                    <div class="export-buttons">
                        <button class="export-btn" onclick="exportToPDF()">📄 Export to PDF</button>
                        <button class="export-btn" onclick="exportToCSV()">📊 Export to CSV</button>
                        <button class="export-btn" onclick="window.print()">🖨️ Print</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.31/jspdf.plugin.autotable.min.js"></script>
    
    <script>
        // Auto-calculate non-ECA distance for Route A
        document.getElementById('totalDistanceA').addEventListener('input', updateNonEcaDistanceA);
        document.getElementById('ecaDistanceA').addEventListener('input', updateNonEcaDistanceA);

        function updateNonEcaDistanceA() {
            const total = parseFloat(document.getElementById('totalDistanceA').value) || 0;
            const eca = parseFloat(document.getElementById('ecaDistanceA').value) || 0;
            const nonEca = Math.max(0, total - eca);
            document.getElementById('nonEcaDistanceA').value = nonEca.toFixed(1);
        }

        // Auto-calculate non-ECA distance for Route B
        document.getElementById('totalDistanceB').addEventListener('input', updateNonEcaDistanceB);
        document.getElementById('ecaDistanceB').addEventListener('input', updateNonEcaDistanceB);

        function updateNonEcaDistanceB() {
            const total = parseFloat(document.getElementById('totalDistanceB').value) || 0;
            const eca = parseFloat(document.getElementById('ecaDistanceB').value) || 0;
            const nonEca = Math.max(0, total - eca);
            document.getElementById('nonEcaDistanceB').value = nonEca.toFixed(1);
        }

        // Load saved values from session storage
        window.addEventListener('load', function() {
            const fieldsToSave = ['vlsfoPrice', 'mgoPrice', 'usAuthority'];
            fieldsToSave.forEach(field => {
                const saved = sessionStorage.getItem(field);
                if (saved) {
                    document.getElementById(field).value = saved;
                }
            });
        });

        // Save values to session storage on change
        ['vlsfoPrice', 'mgoPrice', 'usAuthority'].forEach(field => {
            document.getElementById(field).addEventListener('change', function() {
                sessionStorage.setItem(field, this.value);
            });
        });

        function validateInputs() {
            let isValid = true;
            
            const totalDistanceA = parseFloat(document.getElementById('totalDistanceA').value);
            const ecaDistanceA = parseFloat(document.getElementById('ecaDistanceA').value);
            const totalDistanceB = parseFloat(document.getElementById('totalDistanceB').value);
            const ecaDistanceB = parseFloat(document.getElementById('ecaDistanceB').value);
            
            // Clear previous errors
            document.querySelectorAll('.validation-error').forEach(el => el.classList.remove('show'));
            
            // Validate Route A
            if (!totalDistanceA || totalDistanceA <= 0) {
                document.getElementById('totalDistanceAError').classList.add('show');
                isValid = false;
            }
            
            if (ecaDistanceA < 0) {
                document.getElementById('ecaDistanceAError').textContent = 'Cannot be negative';
                document.getElementById('ecaDistanceAError').classList.add('show');
                isValid = false;
            }
            
            if (ecaDistanceA > totalDistanceA) {
                document.getElementById('ecaDistanceAError').textContent = 'Cannot exceed total distance';
                document.getElementById('ecaDistanceAError').classList.add('show');
                isValid = false;
            }

            // Validate Route B
            if (!totalDistanceB || totalDistanceB <= 0) {
                document.getElementById('totalDistanceBError').classList.add('show');
                isValid = false;
            }
            
            if (ecaDistanceB < 0) {
                document.getElementById('ecaDistanceBError').textContent = 'Cannot be negative';
                document.getElementById('ecaDistanceBError').classList.add('show');
                isValid = false;
            }
            
            if (ecaDistanceB > totalDistanceB) {
                document.getElementById('ecaDistanceBError').textContent = 'Cannot exceed total distance';
                document.getElementById('ecaDistanceBError').classList.add('show');
                isValid = false;
            }
            
            return isValid;
        }

        function calculateVoyage() {
            if (!validateInputs()) {
                alert('Please fix the validation errors before calculating.');
                return;
            }

            // Get inputs
            const inputs = {
                speed: parseFloat(document.getElementById('speed').value),
                avgConsumption: parseFloat(document.getElementById('avgConsumption').value),
                vlsfoPrice: parseFloat(document.getElementById('vlsfoPrice').value),
                mgoPrice: parseFloat(document.getElementById('mgoPrice').value),
                usAuthority: parseFloat(document.getElementById('usAuthority').value),
                additionalCosts: parseFloat(document.getElementById('additionalCosts').value) || 0
            };

            // Route A
            const routeA = {
                totalDistance: parseFloat(document.getElementById('totalDistanceA').value),
                ecaDistance: parseFloat(document.getElementById('ecaDistanceA').value),
                nonEcaDistance: parseFloat(document.getElementById('nonEcaDistanceA').value)
            };

            // Route B
            const routeB = {
                totalDistance: parseFloat(document.getElementById('totalDistanceB').value),
                ecaDistance: parseFloat(document.getElementById('ecaDistanceB').value),
                nonEcaDistance: parseFloat(document.getElementById('nonEcaDistanceB').value)
            };

            // Calculate voyage metrics for Route A
            const resultsA = calculateRoute(routeA, inputs);
            
            // Calculate voyage metrics for Route B
            const resultsB = calculateRoute(routeB, inputs);

            // Display comparison
            displayComparison(routeA, routeB, resultsA, resultsB, inputs);
        }

        function calculateRoute(route, inputs) {
            const totalTime = route.totalDistance / inputs.speed / 24; // days
            const ecaTime = route.ecaDistance / inputs.speed / 24; // days
            const nonEcaTime = route.nonEcaDistance / inputs.speed / 24; // days

            // Use average consumption for both
            const mgoConsumption = ecaTime * inputs.avgConsumption;
            const vlsfoConsumption = nonEcaTime * inputs.avgConsumption;
            const totalFuel = mgoConsumption + vlsfoConsumption;

            const mgoCost = mgoConsumption * inputs.mgoPrice;
            const vlsfoCost = vlsfoConsumption * inputs.vlsfoPrice;
            const bunkerCost = mgoCost + vlsfoCost;

            // Total voyage cost is ONLY bunker + additional costs (no TCE)
            const totalVoyageCost = bunkerCost + inputs.additionalCosts;

            return {
                totalTime,
                ecaTime,
                nonEcaTime,
                mgoConsumption,
                vlsfoConsumption,
                totalFuel,
                mgoCost,
                vlsfoCost,
                bunkerCost,
                totalVoyageCost
            };
        }

        function displayComparison(routeA, routeB, resultsA, resultsB, inputs) {
            const tbody = document.getElementById('resultsTableBody');
            tbody.innerHTML = '';

            // Calculate time difference and TCE advantage
            const timeDiffDays = Math.abs(resultsA.totalTime - resultsB.totalTime);
            const fasterRoute = resultsA.totalTime < resultsB.totalTime ? 'A' : 'B';
            const tceAdvantage = timeDiffDays * inputs.usAuthority;

            // Calculate net cost (bunker cost - TCE advantage for faster route)
            const netCostA = resultsA.totalVoyageCost - (fasterRoute === 'A' ? tceAdvantage : 0);
            const netCostB = resultsB.totalVoyageCost - (fasterRoute === 'B' ? tceAdvantage : 0);

            const rows = [
                { label: 'COSTS', valueA: '', valueB: '', isHeader: true },
                { label: 'MGO Cost', valueA: '$' + formatNumber(resultsA.mgoCost, 0), valueB: '$' + formatNumber(resultsB.mgoCost, 0), compareNumeric: true, numA: resultsB.mgoCost, numB: resultsA.mgoCost, lowerIsBetter: true },
                { label: 'VLSFO Cost', valueA: '$' + formatNumber(resultsA.vlsfoCost, 0), valueB: '$' + formatNumber(resultsB.vlsfoCost, 0), compareNumeric: true, numA: resultsB.vlsfoCost, numB: resultsA.vlsfoCost, lowerIsBetter: true },
                { label: 'Additional Costs', valueA: '$' + formatNumber(inputs.additionalCosts, 0), valueB: '$' + formatNumber(inputs.additionalCosts, 0) },
                { label: 'Total Bunker Cost', valueA: '$' + formatNumber(resultsA.totalVoyageCost, 0), valueB: '$' + formatNumber(resultsB.totalVoyageCost, 0), compareNumeric: true, numA: resultsB.totalVoyageCost, numB: resultsA.totalVoyageCost, lowerIsBetter: true },
                
                { label: 'TIME VALUE ADJUSTMENT', valueA: '', valueB: '', isHeader: true },
                { label: 'Time Advantage', valueA: fasterRoute === 'A' ? formatTime(timeDiffDays) + ' faster' : '-', valueB: fasterRoute === 'B' ? formatTime(timeDiffDays) + ' faster' : '-' },
                { label: 'TCE Credit (Early Arrival)', valueA: fasterRoute === 'A' ? '-$' + formatNumber(tceAdvantage, 0) : '$0', valueB: fasterRoute === 'B' ? '-$' + formatNumber(tceAdvantage, 0) : '$0', compareNumeric: true, numA: fasterRoute === 'A' ? -tceAdvantage : 0, numB: fasterRoute === 'B' ? -tceAdvantage : 0, lowerIsBetter: true },
                { label: 'NET EFFECTIVE COST', valueA: '$' + formatNumber(netCostA, 0), valueB: '$' + formatNumber(netCostB, 0), isBold: true, compareNumeric: true, numA: netCostB, numB: netCostA, lowerIsBetter: true }
            ];

            rows.forEach(row => {
                const tr = document.createElement('tr');
                if (row.isHeader) {
                    tr.classList.add('route-header');
                }
                
                const tdLabel = document.createElement('td');
                tdLabel.textContent = row.label;
                tdLabel.classList.add('metric-label');
                if (row.isBold) {
                    tdLabel.style.fontSize = '16px';
                    tdLabel.style.fontWeight = '700';
                }
                
                const tdValueA = document.createElement('td');
                tdValueA.textContent = row.valueA;
                if (row.isBold) {
                    tdValueA.style.fontSize = '16px';
                    tdValueA.style.fontWeight = '700';
                }
                if (row.compareNumeric && row.numA < row.numB) {
                    tdValueA.classList.add(row.lowerIsBetter ? 'best-value' : 'worst-value');
                } else if (row.compareNumeric && row.numA > row.numB) {
                    tdValueA.classList.add(row.lowerIsBetter ? 'worst-value' : 'best-value');
                }

                const tdValueB = document.createElement('td');
                tdValueB.textContent = row.valueB;
                if (row.isBold) {
                    tdValueB.style.fontSize = '16px';
                    tdValueB.style.fontWeight = '700';
                }
                if (row.compareNumeric && row.numB < row.numA) {
                    tdValueB.classList.add(row.lowerIsBetter ? 'best-value' : 'worst-value');
                } else if (row.compareNumeric && row.numB > row.numA) {
                    tdValueB.classList.add(row.lowerIsBetter ? 'worst-value' : 'best-value');
                }
                
                tr.appendChild(tdLabel);
                tr.appendChild(tdValueA);
                tr.appendChild(tdValueB);
                tbody.appendChild(tr);
            });

            // Show recommendation - ONLY the optimal route
            const recommendationsDiv = document.getElementById('recommendations');
            const optimalRoute = netCostA < netCostB ? 'A' : 'B';
            const optimalCost = optimalRoute === 'A' ? netCostA : netCostB;
            const savings = Math.abs(netCostA - netCostB);
            
            // Create concise one-sentence explanation
            let explanation = '';
            if (fasterRoute === optimalRoute) {
                // Faster route wins
                const tceValue = formatNumber(tceAdvantage, 0);
                explanation = `Time savings of ${formatTime(timeDiffDays)} provides $${tceValue} in early arrival value, more than offsetting the higher bunker costs.`;
            } else {
                // Slower route wins
                explanation = `Lower bunker costs of $${formatNumber(savings + tceAdvantage, 0)} outweigh the ${formatTime(timeDiffDays)} time disadvantage valued at $${formatNumber(tceAdvantage, 0)}.`;
            }

            recommendationsDiv.innerHTML = `
                <div class="recommendation lowest-cost">
                    <span class="recommendation-icon">🏆</span>
                    <div>
                        <strong>OPTIMAL ROUTE: Route ${optimalRoute}</strong><br>
                        Net Effective Cost: $${formatNumber(optimalCost, 0)} (saves $${formatNumber(savings, 0)} vs Route ${optimalRoute === 'A' ? 'B' : 'A'})<br>
                        <span style="font-size: 13px; opacity: 0.9; margin-top: 5px; display: block;">${explanation}</span>
                    </div>
                </div>
            `;

            // Show results section
            document.getElementById('resultsSection').classList.add('show');
            document.getElementById('resultsSection').scrollIntoView({ behavior: 'smooth' });
        }

        function formatNumber(num, decimals = 0) {
            return num.toFixed(decimals).replace(/\B(?=(\d{3})+(?!\d))/g, ",");
        }

        function formatTime(days) {
            const wholeDays = Math.floor(days);
            const hours = Math.round((days - wholeDays) * 24);
            return `${days.toFixed(2)} days (${wholeDays}d ${hours}h)`;
        }

        function exportToPDF() {
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF();
            
            doc.setFontSize(18);
            doc.text('NORDEN VOYAGE COMPARISON', 14, 20);
            
            doc.setFontSize(10);
            doc.text('Created by Andrew Immink', 14, 28);
            doc.text('Generated: ' + new Date().toLocaleDateString(), 14, 34);
            
            const tableData = [];
            document.querySelectorAll('#resultsTableBody tr').forEach(tr => {
                const cells = tr.querySelectorAll('td');
                if (cells.length === 3) {
                    tableData.push([cells[0].textContent, cells[1].textContent, cells[2].textContent]);
                }
            });
            
            doc.autoTable({
                startY: 40,
                head: [['Metric', 'Route A', 'Route B']],
                body: tableData,
                theme: 'grid',
                headStyles: { fillColor: [30, 60, 114] }
            });
            
            doc.save('voyage-comparison.pdf');
        }

        function exportToCSV() {
            let csv = 'Metric,Route A,Route B\n';
            document.querySelectorAll('#resultsTableBody tr').forEach(tr => {
                const cells = tr.querySelectorAll('td');
                if (cells.length === 3) {
                    csv += `"${cells[0].textContent}","${cells[1].textContent}","${cells[2].textContent}"\n`;
                }
            });
            
            const blob = new Blob([csv], { type: 'text/csv' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'voyage-comparison.csv';
            a.click();
        }
    </script>
</body>
</html>
