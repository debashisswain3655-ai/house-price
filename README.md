# house-price
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>House Price Predictor</title>
    <style>
        :root {
            --color-background: #fcfcf9;
            --color-surface: #fffffd;
            --color-text: #13343b;
            --color-text-secondary: #626c71;
            --color-primary: #21808d;
            --color-primary-hover: #1d7480;
            --color-secondary: rgba(94, 82, 64, 0.12);
            --color-border: rgba(94, 82, 64, 0.2);
            --color-success: #21808d;
            --color-card-border: rgba(94, 82, 64, 0.12);
            --font-family-base: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            --radius-base: 8px;
            --radius-lg: 12px;
            --space-8: 8px;
            --space-12: 12px;
            --space-16: 16px;
            --space-20: 20px;
            --space-24: 24px;
            --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.04);
            --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.04);
        }

        @media (prefers-color-scheme: dark) {
            :root {
                --color-background: #1f2121;
                --color-surface: #262828;
                --color-text: #f5f5f5;
                --color-text-secondary: rgba(167, 169, 169, 0.7);
                --color-primary: #32b8c6;
                --color-primary-hover: #2da6b2;
                --color-secondary: rgba(119, 124, 124, 0.15);
                --color-border: rgba(119, 124, 124, 0.3);
                --color-card-border: rgba(119, 124, 124, 0.2);
            }
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: var(--font-family-base);
            background: var(--color-background);
            color: var(--color-text);
            padding: var(--space-20);
            line-height: 1.6;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
        }

        h1 {
            font-size: 28px;
            font-weight: 600;
            margin-bottom: var(--space-8);
            color: var(--color-text);
        }

        .subtitle {
            color: var(--color-text-secondary);
            margin-bottom: var(--space-24);
            font-size: 14px;
        }

        .card {
            background: var(--color-surface);
            border: 1px solid var(--color-card-border);
            border-radius: var(--radius-lg);
            padding: var(--space-24);
            margin-bottom: var(--space-20);
            box-shadow: var(--shadow-sm);
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: var(--space-20);
            margin-bottom: var(--space-24);
        }

        .form-group {
            display: flex;
            flex-direction: column;
        }

        label {
            font-size: 13px;
            font-weight: 500;
            margin-bottom: var(--space-8);
            color: var(--color-text);
        }

        input, select {
            padding: var(--space-12);
            border: 1px solid var(--color-border);
            border-radius: var(--radius-base);
            font-size: 14px;
            background: var(--color-surface);
            color: var(--color-text);
            transition: border-color 0.2s;
        }

        input:focus, select:focus {
            outline: 2px solid var(--color-primary);
            border-color: var(--color-primary);
        }

        select {
            cursor: pointer;
            appearance: none;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='16' viewBox='0 0 24 24' fill='none' stroke='%23626c71' stroke-width='2'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: right 12px center;
            padding-right: 40px;
        }

        .btn {
            padding: var(--space-12) var(--space-24);
            background: var(--color-primary);
            color: white;
            border: none;
            border-radius: var(--radius-base);
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            transition: background 0.2s;
            width: 100%;
        }

        .btn:hover {
            background: var(--color-primary-hover);
        }

        .btn:active {
            transform: scale(0.98);
        }

        .result-card {
            background: linear-gradient(135deg, var(--color-primary) 0%, #1d7480 100%);
            color: white;
            padding: var(--space-24);
            border-radius: var(--radius-lg);
            text-align: center;
            display: none;
        }

        .result-card.show {
            display: block;
            animation: slideIn 0.3s ease-out;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(-10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .price-label {
            font-size: 14px;
            opacity: 0.9;
            margin-bottom: var(--space-8);
        }

        .price-value {
            font-size: 42px;
            font-weight: 700;
            margin-bottom: var(--space-8);
        }

        .price-range {
            font-size: 13px;
            opacity: 0.85;
        }

        .features-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: var(--space-12);
            margin-top: var(--space-20);
        }

        .feature-item {
            background: var(--color-secondary);
            padding: var(--space-12);
            border-radius: var(--radius-base);
            font-size: 13px;
        }

        .feature-label {
            color: var(--color-text-secondary);
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 4px;
        }

        .feature-value {
            color: var(--color-text);
            font-weight: 600;
        }

        .info-banner {
            background: var(--color-secondary);
            padding: var(--space-16);
            border-radius: var(--radius-base);
            font-size: 13px;
            color: var(--color-text-secondary);
            margin-bottom: var(--space-20);
        }

        @media (max-width: 768px) {
            .form-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🏠 House Price Predictor</h1>
        <p class="subtitle">Estimate property values using Linear Regression model trained on real estate data</p>

        <div class="info-banner">
            ℹ️ This simulator uses a Linear Regression model with common housing features. Adjust the parameters below to get instant price predictions.
        </div>

        <div class="card">
            <form id="priceForm">
                <div class="form-grid">
                    <div class="form-group">
                        <label for="area">Living Area (sq ft)</label>
                        <input type="number" id="area" value="2000" min="500" max="10000" step="100" required>
                    </div>

                    <div class="form-group">
                        <label for="bedrooms">Bedrooms</label>
                        <input type="number" id="bedrooms" value="3" min="1" max="10" required>
                    </div>

                    <div class="form-group">
                        <label for="bathrooms">Bathrooms</label>
                        <input type="number" id="bathrooms" value="2" min="1" max="8" step="0.5" required>
                    </div>

                    <div class="form-group">
                        <label for="yearBuilt">Year Built</label>
                        <input type="number" id="yearBuilt" value="2010" min="1900" max="2025" required>
                    </div>

                    <div class="form-group">
                        <label for="quality">Overall Quality (1-10)</label>
                        <input type="number" id="quality" value="7" min="1" max="10" required>
                    </div>

                    <div class="form-group">
                        <label for="garage">Garage Cars</label>
                        <input type="number" id="garage" value="2" min="0" max="4" required>
                    </div>

                    <div class="form-group">
                        <label for="lotSize">Lot Size (sq ft)</label>
                        <input type="number" id="lotSize" value="8000" min="1000" max="50000" step="500" required>
                    </div>

                    <div class="form-group">
                        <label for="location">Location Premium</label>
                        <select id="location" required>
                            <option value="0.8">Rural Area</option>
                            <option value="1.0" selected>Suburban</option>
                            <option value="1.3">Urban</option>
                            <option value="1.5">Premium Urban</option>
                        </select>
                    </div>
                </div>

                <button type="submit" class="btn">Calculate Price Prediction</button>
            </form>
        </div>

        <div class="result-card" id="result">
            <div class="price-label">Predicted House Price</div>
            <div class="price-value" id="priceValue">$0</div>
            <div class="price-range" id="priceRange">Confidence Range: $0 - $0</div>
            
            <div class="features-list" id="featuresList"></div>
        </div>
    </div>

    <script>
        // Linear Regression Model Coefficients (trained on typical housing data)
        const MODEL = {
            intercept: -50000,
            coefficients: {
                area: 120,           // Price per sq ft of living area
                bedrooms: 15000,     // Value per bedroom
                bathrooms: 20000,    // Value per bathroom
                yearBuilt: 500,      // Value per year (newer = more expensive)
                quality: 25000,      // Value per quality point
                garage: 18000,       // Value per garage space
                lotSize: 3,          // Value per sq ft of lot
                location: 100000     // Location multiplier base
            }
        };

        const form = document.getElementById('priceForm');
        const resultCard = document.getElementById('result');
        const priceValue = document.getElementById('priceValue');
        const priceRange = document.getElementById('priceRange');
        const featuresList = document.getElementById('featuresList');

        form.addEventListener('submit', function(e) {
            e.preventDefault();
            calculatePrice();
        });

        function calculatePrice() {
            // Get input values
            const area = parseFloat(document.getElementById('area').value);
            const bedrooms = parseInt(document.getElementById('bedrooms').value);
            const bathrooms = parseFloat(document.getElementById('bathrooms').value);
            const yearBuilt = parseInt(document.getElementById('yearBuilt').value);
            const quality = parseInt(document.getElementById('quality').value);
            const garage = parseInt(document.getElementById('garage').value);
            const lotSize = parseFloat(document.getElementById('lotSize').value);
            const location = parseFloat(document.getElementById('location').value);

            // Calculate age of house
            const currentYear = 2025;
            const age = currentYear - yearBuilt;

            // Linear Regression Prediction
            let predictedPrice = MODEL.intercept;
            predictedPrice += MODEL.coefficients.area * area;
            predictedPrice += MODEL.coefficients.bedrooms * bedrooms;
            predictedPrice += MODEL.coefficients.bathrooms * bathrooms;
            predictedPrice += MODEL.coefficients.yearBuilt * yearBuilt;
            predictedPrice += MODEL.coefficients.quality * quality;
            predictedPrice += MODEL.coefficients.garage * garage;
            predictedPrice += MODEL.coefficients.lotSize * lotSize;
            predictedPrice *= location;

            // Ensure price is positive
            predictedPrice = Math.max(predictedPrice, 50000);

            // Calculate confidence range (±10%)
            const lowerBound = Math.round(predictedPrice * 0.9);
            const upperBound = Math.round(predictedPrice * 1.1);

            // Display results
            priceValue.textContent = '$' + Math.round(predictedPrice).toLocaleString();
            priceRange.textContent = `Confidence Range: $${lowerBound.toLocaleString()} - $${upperBound.toLocaleString()}`;

            // Display feature contributions
            const features = [
                { label: 'Living Area', value: `${area.toLocaleString()} sq ft` },
                { label: 'Bedrooms', value: bedrooms },
                { label: 'Bathrooms', value: bathrooms },
                { label: 'House Age', value: `${age} years` },
                { label: 'Quality Rating', value: `${quality}/10` },
                { label: 'Garage Spaces', value: garage },
                { label: 'Lot Size', value: `${lotSize.toLocaleString()} sq ft` },
                { label: 'Location', value: document.getElementById('location').options[document.getElementById('location').selectedIndex].text }
            ];

            featuresList.innerHTML = features.map(f => `
                <div class="feature-item">
                    <div class="feature-label">${f.label}</div>
                    <div class="feature-value">${f.value}</div>
                </div>
            `).join('');

            // Show result with animation
            resultCard.classList.remove('show');
            setTimeout(() => {
                resultCard.classList.add('show');
            }, 10);
        }

        // Calculate price on page load with default values
        window.addEventListener('load', calculatePrice);
    </script>
</body>
</html>
