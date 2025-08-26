# oddball-code-challenge-repo-1756212716994-bergman-fullstack-engineer

# Coding Challenge

## Problem Description

Hello Josh! As a Full Stack Engineer at Wilcore, you will be tasked with building and enhancing form-related services on VA.gov. Your challenge is to develop a simple web application that generates dynamic forms using React, validates user input, and submits the data via a secure API built with Ruby on Rails. Your application should follow the VA Design System and adhere to accessibility standards.

## Requirements

1. Create a React application that allows users to fill out a dynamic form based on JSON schema input.
2. The form should have:
   - Input fields (text, email, number, etc.) generated dynamically from the provided JSON schema.
   - Client-side validation for each input field.
   - Submission functionality that sends the form data to a mock API endpoint (you can simulate this using a simple Ruby on Rails API).
3. Ensure the application is compliant with Section 508 accessibility standards.
4. Include unit tests for your components and validation logic.

## Technical Specifications

- **Front-End:** 
  - Use React (functional components and hooks).
  - Implement styling that follows the VA Design System.
  - Use a JSON schema to define the form structure (you can use a provided example schema).

- **Back-End:** 
  - Create a simple Ruby on Rails API that accepts POST requests to `/api/forms/submit`.
  - Validate and log the incoming data to the console (simulating a database save).
  
- **Accessibility:** 
  - Ensure all form elements have proper labels.
  - Use ARIA roles where necessary.

- **Testing:** 
  - Use Jest and React Testing Library for front-end tests.
  - Use RSpec for back-end tests.

## Evaluation Criteria

Your submission will be evaluated based on the following criteria:

1. **Functionality:** Does the application meet the requirements outlined above?
2. **Code Quality:** Is the code well-structured, clean, and maintainable?
3. **Accessibility Compliance:** Does the application adhere to Section 508 standards?
4. **Testing:** Are there sufficient tests for both the front-end and back-end?
5. **User Experience:** How intuitive and user-friendly is the application?

## Submission Instructions

1. Fork this repository to your own GitHub account.
2. Complete the challenge in your forked repository.
3. Once finished, create a pull request against this repository.
4. Include a README that explains how to run your application, any assumptions made, and instructions for testing.
5. Ensure your code is properly commented.

---

### Starter Code Files

Here are some starter code files to help you get started. Each file contains some intentional bugs for you to identify and fix.

**1. `App.js`** (React Component)

```javascript
import React, { useState } from 'react';
import Form from './Form';
import './App.css';

const App = () => {
  const [formData, setFormData] = useState({});

  const handleSubmit = async (data) => {
    try {
      const response = await fetch('/api/forms/submit', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(data),
      });
      if (!response.ok) throw new Error('Network response was not ok');
      console.log('Form submitted successfully!');
    } catch (error) {
      console.error('Error submitting form:', error);
    }
  };

  return (
    <div className="App">
      <h1>Dynamic Form</h1>
      <Form onSubmit={handleSubmit} />
    </div>
  );
};

export default App;
```

**2. `Form.js`** (Form Component)

```javascript
import React from 'react';
import PropTypes from 'prop-types';

const Form = ({ onSubmit }) => {
  const [formFields, setFormFields] = useState([
    { name: 'email', type: 'email', value: '', required: true },
    { name: 'name', type: 'text', value: '', required: true },
  ]);

  const handleChange = (event) => {
    const { name, value } = event.target;
    setFormFields((prevFields) =>
      prevFields.map((field) =>
        field.name === name ? { ...field, value } : field
      )
    );
  };

  const handleSubmit = (event) => {
    event.preventDefault();
    const data = formFields.reduce((acc, field) => {
      acc[field.name] = field.value;
      return acc;
    }, {});
    onSubmit(data);
  };

  return (
    <form onSubmit={handleSubmit}>
      {formFields.map((field) => (
        <div key={field.name}>
          <label>{field.name}</label>
          <input
            type={field.type}
            name={field.name}
            value={field.value}
            onChange={handleChange}
            required={field.required}
          />
        </div>
      ))}
      <button type="submit">Submit</button>
    </form>
  );
};

Form.propTypes = {
  onSubmit: PropTypes.func.isRequired,
};

export default Form;
```

**3. `api_controller.rb`** (Rails API Controller)

```ruby
class Api::FormsController < ApplicationController
  def submit
    # Simulate saving data to the database
    logger.info "Received form data: #{params[:data]}"
    render json: { message: 'Form submitted successfully!' }, status: :ok
  end
end
```

--- 

Good luck, and remember to have fun while coding!