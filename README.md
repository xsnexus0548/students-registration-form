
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

