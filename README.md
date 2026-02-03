# Band Name Generator

A simple and fun web application that generates random band names by combining adjectives and nouns. Built with Node.js, Express, and EJS.

## Technology Stack

- **Node.js**: Runtime environment.
- **Express.js**: Web framework.
- **EJS**: Embedded JavaScript templating for dynamic views.

## How to Run

1.  **Install Dependencies:**
    Make sure you have Node.js installed. Then run:

    ```bash
    npm install
    ```

2.  **Start the Server:**

    ```bash
    node index.js
    ```

    OR (if you have nodemon installed)

    ```bash
    nodemon index.js
    ```

3.  **Open in Browser:**
    Navigate to `http://localhost:3000`

## Code Overview

### Random Name Logic (`index.js`)

Here is how the random adjective and noun are selected:

```javascript
app.post("/submit", (req, res) => {
  const randomAdj = adj[Math.floor(Math.random() * adj.length)];
  const randomNoun = noun[Math.floor(Math.random() * noun.length)];
  res.render("index.ejs", {
    adjective: randomAdj,
    noun: randomNoun,
  });
});
```

### Dynamic Rendering (`views/index.ejs`)

The EJS template checks if an adjective and noun are passed and displays them, or shows a welcome message otherwise:

```ejs
<% if (locals.adjective && locals.noun) { %>
    <h1>
      <%= adjective %>
        <%= noun %>
    </h1>
    <% } else { %>
      <h1>Welcome to the Band Generator 🤟</h1>
      <% } %>
```

## Project Structure

- `index.js`: Main server file containing logic and data lists.
- `views/`: Contains EJS templates.
- `public/`: Static files (CSS, etc.).
