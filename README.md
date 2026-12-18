# Ex06 BMI Calculator
## Date: 18/12/2026

## AIM
To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS

### STEP 1: Initialize React Project

<li>Create a new React app using create-react-app.</li>
<li>Install React Router using:</li>
npm install react-router-dom

### STEP 2: Set Up Routing

Create routing structure with react-router-dom:

<li>Home route (/) – Intro or Navigation</li>

<li>BMI Calculator route (/bmi)</li>

<li>Result route (/result)</li>

### STEP 3: Design the BMI Form Page

<li>Create a form to accept Height (in cm or m) and Weight (in kg).</li>

<li>On form submit, navigate to the result page with entered values via URL query params or context/state.</li>

## STEP 4: Handle Input Validation

<li>Check if height and weight are valid numbers.</li>

<li>Optionally, show error messages for invalid inputs.</li>

### STEP 5: Perform BMI Calculation

<li>In the result component:

<li>Extract height and weight from the route (URL or passed state).</li>

<li>Apply the BMI formula:</li>

![image](https://github.com/user-attachments/assets/ec785506-c96b-489e-8783-fb1a5d36101a)
​
 
<li>Convert height from cm to m if needed.</li></li>

### STEP 6: Display Result

<li>Show calculated BMI.</li>

<li>Show category based on BMI range:

<li>Underweight, Normal, Overweight, Obese, etc.</li></li>

### STEP 7: Navigation Options

<li>Provide a button to go back to the BMI form to calculate again.</li>

### STEP 8: Enhancements

<li>Add styling using CSS or Tailwind.</li>

## PROGRAM

App.jsx
```jsx
import { useState } from 'react';
import './App.css';

const BMI_CATEGORIES = [
  {
    key: 'underweight',
    label: 'Underweight',
    range: 'Below 18.5',
  },
  {
    key: 'normal',
    label: 'Normal Weight',
    range: '18.5 – 24.9',
  },
  {
    key: 'overweight',
    label: 'Overweight',
    range: '25.0 – 29.9',
  },
  {
    key: 'obese',
    label: 'Obese',
    range: '30.0 & above',
  },
];

function getBmiCategory(bmiValue) {
  if (bmiValue < 18.5) {
    return { label: 'Underweight', key: 'underweight' };
  }
  if (bmiValue < 25) {
    return { label: 'Normal Weight', key: 'normal' };
  }
  if (bmiValue < 30) {
    return { label: 'Overweight', key: 'overweight' };
  }
  return { label: 'Obese', key: 'obese' };
}

function validateInputs(weightInput, heightInput) {
  const trimmedWeight = weightInput.trim();
  const trimmedHeight = heightInput.trim();

  if (!trimmedWeight && !trimmedHeight) {
    return 'Please enter both weight and height.';
  }
  if (!trimmedWeight) {
    return 'Please enter your weight in kilograms.';
  }
  if (!trimmedHeight) {
    return 'Please enter your height in centimeters.';
  }

  const weightNum = Number(trimmedWeight);
  const heightNum = Number(trimmedHeight);

  if (!Number.isFinite(weightNum) || !Number.isFinite(heightNum)) {
    return 'Please enter valid numeric values for weight and height.';
  }
  if (weightNum <= 0 && heightNum <= 0) {
    return 'Weight and height must both be greater than zero.';
  }
  if (weightNum <= 0) {
    return 'Weight must be greater than zero.';
  }
  if (heightNum <= 0) {
    return 'Height must be greater than zero.';
  }

  return '';
}

function App() {
  const [weight, setWeight] = useState('');
  const [height, setHeight] = useState('');
  const [bmi, setBmi] = useState(null);
  const [category, setCategory] = useState(null);
  const [error, setError] = useState('');

  const handleInputChange = (setter) => (event) => {
    setter(event.target.value);
    if (error) {
      setError('');
    }
  };

  const handleInputKeyDown = (event) => {
    if (event.key === 'Enter') {
      event.preventDefault();
      handleCalculate();
    }
  };

  const handleCalculate = () => {
    const validationError = validateInputs(weight, height);
    if (validationError) {
      setError(validationError);
      setBmi(null);
      setCategory(null);
      return;
    }

    const weightKg = Number(weight.trim());
    const heightMeters = Number(height.trim()) / 100;
    const rawBmi = weightKg / (heightMeters * heightMeters);

    if (!Number.isFinite(rawBmi)) {
      setError('Entered values are out of range. Please check your weight and height.');
      setBmi(null);
      setCategory(null);
      return;
    }

    const roundedBmi = Number(rawBmi.toFixed(1));

    setError('');
    setBmi(roundedBmi.toFixed(1));
    setCategory(getBmiCategory(roundedBmi));
  };

  const handleReset = () => {
    setWeight('');
    setHeight('');
    setBmi(null);
    setCategory(null);
    setError('');
  };

  return (
    <main className="page-wrapper">
      <section className="bmi-card" aria-labelledby="calculator-title">
        <header className="card-header">
          <span className="experiment-badge">
            Solving Complex Engineering Problems &middot; Ex.06
          </span>
          <h1 id="calculator-title" className="card-title">
            BMI Calculator
          </h1>
          <p className="card-subtitle">
            Enter your weight and height to check your Body Mass Index.
          </p>
        </header>

        <form className="bmi-form" onSubmit={(e) => e.preventDefault()} noValidate>
          <div className="input-group">
            <label htmlFor="weight-input" className="input-label">
              Weight (in kg)
            </label>
            <div className="input-control">
              <input
                id="weight-input"
                type="number"
                step="any"
                inputMode="decimal"
                className="number-input"
                placeholder="e.g. 68"
                value={weight}
                onChange={handleInputChange(setWeight)}
                onKeyDown={handleInputKeyDown}
              />
              <span className="input-unit" aria-hidden="true">
                kg
              </span>
            </div>
          </div>

          <div className="input-group">
            <label htmlFor="height-input" className="input-label">
              Height (in cm)
            </label>
            <div className="input-control">
              <input
                id="height-input"
                type="number"
                step="any"
                inputMode="decimal"
                className="number-input"
                placeholder="e.g. 172"
                value={height}
                onChange={handleInputChange(setHeight)}
                onKeyDown={handleInputKeyDown}
              />
              <span className="input-unit" aria-hidden="true">
                cm
              </span>
            </div>
          </div>

          {error && (
            <div className="error-message" role="alert">
              {error}
            </div>
          )}

          <div className="button-group">
            <button
              type="button"
              className="btn btn-primary"
              onClick={handleCalculate}
            >
              Calculate BMI
            </button>
            <button
              type="button"
              className="btn btn-secondary"
              onClick={handleReset}
            >
              Reset
            </button>
          </div>
        </form>

        {bmi !== null && category && (
          <div
            className={`result-box result-${category.key}`}
            aria-live="polite"
          >
            <div className="result-header">
              <span className="result-label">Your BMI</span>
              <span className={`category-badge badge-${category.key}`}>
                {category.label}
              </span>
            </div>
            <div className="result-value-row">
              <span className="result-value">{bmi}</span>
              <span className="result-unit">kg/m²</span>
            </div>
          </div>
        )}

        <div className="reference-section" aria-label="BMI categories reference">
          <h2 className="reference-title">BMI Categories</h2>
          <ul className="reference-list">
            {BMI_CATEGORIES.map((item) => {
              const isActive = category?.key === item.key;
              return (
                <li
                  key={item.key}
                  className={`reference-item reference-${item.key} ${
                    isActive ? 'is-active' : ''
                  }`}
                >
                  <span className="reference-name">{item.label}</span>
                  <span className="reference-range">{item.range}</span>
                </li>
              );
            })}
          </ul>
        </div>
      </section>
    </main>
  );
}

export default App;

```


## OUTPUT

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1ad5ba72-6e59-454f-8036-50e7a671d51b" />



## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.
