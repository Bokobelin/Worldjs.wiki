# Learn routing
In World.js you can route like this:

```
<script>
const app = new WorldRouter();
app.addRoute('/', () => {
    return '<h1>Welcome to World.js!</h1>';
});
</script>
```

You need to include a reference to the world-router script before this example.
This framework is special: you **MUST** have a div with the id of `app` and all links to pages added via the router must have the `nav-link` class. You also have to navigate to the page you want to display for it to display.

A complete example:
```
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>World.js demo</title>
    <style>
        html, body {
            height: 100%;
            margin: 0;
        }

        body {
            display: flex;
            flex-direction: column;
        }

        .content {
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        .app {
            flex: 1;
        }

        footer {
            background-color: #f1f1f1;
            text-align: center;
            padding: 1rem;
        }

        nav {
            background-color: #f1f1f1;
            text-align: center;
            padding: 1rem;
        }

        a {
            font-size: large;
            font-family: Verdana, Geneva, Tahoma, sans-serif;
        }
    </style>
    <script src="../world-router.js"></script>
    <script src="../world-suspense.js" defer></script>
</head>
<body>
    <div class="content">
        <nav>
            <a href="/" class="nav-link">Home</a>
            <a href="/about" class="nav-link">About</a>
            <a href="/contact" class="nav-link">Contact</a>
            <a href="/download" class="nav-link">Get it now!</a>
            <a href="/documentation" class="nav-link">Learn here!</a>
        </nav>
        <div id="app">Hello, World</div>
        <footer>&copy;2024 CodeurGeek</footer>
    </div>
    <script>
        // Usage
        const app = new WorldRouter();

        app.addRoutePage('/', 'pages/home.html')

        app.addRoute('/contact', () => '<h1>Contact Page</h1>');

        app.addRoutePage('/download', 'pages/downloads.html');

        app.addRoutePage('/learn-defering', 'pages/learning/defering-tutorial.html');

        app.addRoutePage('/documentation', 'pages/learning/learning_hub.html');

        app.addRoutePage('/learn-suspense', 'pages/learning/suspense-tutorial.html');

        app.addRoutePage('/learn-rpcrouting', 'pages/learning/rpcrouter-tutorial.html');

        app.navigate('/');
    </script>
</body>
</html>
```