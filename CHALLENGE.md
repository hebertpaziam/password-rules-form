# Original challenge statement

> This file is an English summary of the original technical-challenge requirements the project was built against. The original Portuguese statement and the layout mocks are kept untouched in [`instructions/README.md`](instructions/README.md) and [`instructions/images/`](instructions/images/). The project README describes the solution.

## Goal

Build a simple page that solves the password puzzle below and lets the user submit a password, together with a name and an e-mail, to a predefined REST API. A basic layout is provided and should be followed.

## The puzzle

You are a security specialist hired to break into a company's system. While investigating, you found that valid passwords follow a pattern:

- Passwords are 6-digit numbers.
- The password must be within the range **184759 to 856920**.
- Two adjacent digits must be equal (like `22` in `122346`).
- Reading from left to right, digits may only increase or stay the same (like `111237` or `135678`).

Examples:

- `222222` is valid (has an adjacent repeated `2` and never decreases).
- `236775` is not valid (digits decrease in the `75` segment).
- `135789` is not valid (no adjacent repeated digits).

The application must validate the password typed by the user and only allow the form to be submitted when it is valid. When it is invalid, the user must be told which rules were violated.

## Application requirements

- A web page where the user fills in **name**, **e-mail** and **password** and sends them to the API below.
- **Name** is required.
- **E-mail** is required and must match an e-mail pattern.
- The submit button must stay disabled while the form is invalid (missing name, invalid e-mail or invalid password).
- Every field and the button must be disabled while the result is being sent to the API.
- **The password rules may change at any time**: new rules may be added and existing ones removed, so the application must be built in a way that makes such changes easy.
- The project must contain unit tests (any framework).
- The project must use TypeScript or ECMAScript 6+.
- Provide step-by-step instructions to run the application (for example a `README.md` at the root).
- Provide a short description of the solution.

## Optional requirements

- Responsive page: it looks different at phone resolution.
- Use of a CSS pre-processor or functional CSS.
- End-to-end tests.

## What is evaluated

- Solution architecture.
- Object-oriented good practices.
- Design patterns.
- Organisation.
- CSS architecture (BEM, SMACSS, ITCSS or another of your choice).
- Overall behaviour and presentation of the UI/UX.

## Mocks

Desktop mocks are provided for the initial state, ready-to-submit state, invalid password, successful submission and failed submission, plus one mobile mock. See `instructions/images/`.

## API

Send the form content to:

```
POST https://61e036950f3bdb0017934eb0.mockapi.io/api/valid-passwords/results
```

Body schema:

```json
{
  "name": "<name>",
  "email": "<email>",
  "password": "<password>"
}
```

A response with HTTP status `201` (created) counts as a successful submission. The API is only a mock and does not validate the request (it always returns `201`), but the application must be prepared for a different result in the future.
