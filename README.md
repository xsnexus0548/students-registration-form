# students-registration-form
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Registration</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <main class="form-card">
    <header class="form-header">
      <h1>Student Registration</h1>
      <p>Fill in your details to get started.</p>
    </header>

    <form action="#" method="post">
      <div class="form-grid">
        <div class="field">
          <label for="first-name">First name</label>
          <input type="text" id="first-name" name="first_name"
                 autocomplete="given-name" required>
        </div>

        <div class="field">
          <label for="last-name">Last name</label>
          <input type="text" id="last-name" name="last_name"
                 autocomplete="family-name" required>
        </div>

        <div class="field">
          <label for="email">Email address</label>
          <input type="email" id="email" name="email"
                 autocomplete="email" required>
        </div>

        <div class="field">
          <label for="phone">Phone number</label>
          <input type="tel" id="phone" name="phone"
                 autocomplete="tel" required>
        </div>

        <div class="field">
          <label for="date-of-birth">Date of birth</label>
          <input type="date" id="date-of-birth" name="date_of_birth" required>
        </div>

        <div class="field">
          <label for="course">Course</label>
          <select id="course" name="course" required>
            <option value="" disabled selected>Select a course</option>
            <option value="computer-science">Computer Science</option>
            <option value="business">Business</option>
            <option value="engineering">Engineering</option>
            <option value="arts">Arts and Humanities</option>
            <option value="science">Natural Sciences</option>
          </select>
        </div>

        <div class="field field-full">
          <label for="address">Home address</label>
          <textarea id="address" name="address" rows="3"
                    autocomplete="street-address" required></textarea>
        </div>
      </div>

      <label class="checkbox-field">
        <input type="checkbox" name="terms" required>
        <span>I confirm that the information provided is accurate.</span>
      </label>

      <button type="submit">Register</button>
    </form>
  </main>
</body>
</html>
* {
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  margin: 0;
  padding: 32px 16px;
  display: grid;
  place-items: center;
  background: #f1f5f9;
  color: #172033;
  font-family: Arial, Helvetica, sans-serif;
}

.form-card {
  width: min(100%, 680px);
  padding: 36px;
  background: #fff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  box-shadow: 0 16px 40px rgb(15 23 42 / 8%);
}

.form-header {
  margin-bottom: 28px;
  text-align: center;
}

.form-header h1 {
  margin: 0 0 8px;
  font-size: clamp(1.7rem, 5vw, 2.2rem);
}

.form-header p {
  margin: 0;
  color: #64748b;
  line-height: 1.5;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.field-full {
  grid-column: 1 / -1;
}

.field label {
  font-size: 0.9rem;
  font-weight: 600;
}

input,
select,
textarea {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  background: #fff;
  color: inherit;
  font: inherit;
}

textarea {
  resize: vertical;
}

input:focus,
select:focus,
textarea:focus {
  outline: 3px solid rgb(37 99 235 / 18%);
  border-color: #2563eb;
}

.checkbox-field {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin: 22px 0;
  color: #475569;
  font-size: 0.9rem;
  line-height: 1.5;
}

.checkbox-field input {
  width: 17px;
  height: 17px;
  margin: 2px 0 0;
  accent-color: #2563eb;
}

button {
  width: 100%;
  padding: 14px 18px;
  border: 0;
  border-radius: 8px;
  background: #2563eb;
  color: #fff;
  font: inherit;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s ease;
}

button:hover {
  background: #1d4ed8;
}

button:focus-visible {
  outline: 3px solid #93c5fd;
  outline-offset: 3px;
}

@media (max-width: 560px) {
  .form-card {
    padding: 26px 20px;
  }

  .form-grid {
    grid-template-columns: 1fr;
    gap: 16px;
  }
}
