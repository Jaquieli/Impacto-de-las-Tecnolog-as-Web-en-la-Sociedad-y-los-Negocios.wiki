<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contacto</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Contacto</h1>
    </header>
    <nav>
        <ul>
            <li><a href="index.html">Inicio</a></li>
            <li><a href="society.html">Impacto en la Sociedad</a></li>
            <li><a href="business.html">Impacto en los Negocios</a></li>
            <li><a href="contact.html">Contacto</a></li>
        </ul>
    </nav>
    <main>
        <section>
            <h2>Formulario de Contacto</h2>
            <article>
                <form action="submit_form.php" method="post">
                    <label for="name">Nombre:</label>
                    <input type="text" id="name" name="name" required>
                    <label for="email">impactotweb@sociedad.com:</label>
                    <input type="email" id="email" name="email" required>
                    <label for="message">Información:</label>
                    <textarea id="message" name="message" required></textarea>
                    <button type="submit">Enviar</button>
                </form>
            </article>
        </section>
    </main>
    <footer>
        <p>&copy; 2024 Impacto de las Tecnologías Web. Todos los derechos reservados.</p>
    </footer>
</body>
</html>
