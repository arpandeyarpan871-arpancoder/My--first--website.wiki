Welcome to the My--first--website wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kabitaarpan Wiki</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            line-height: 1.6;
            color: #202122;
            background: #f8f9fa;
        }
        
        .header {
            background: #fff;
            border-bottom: 1px solid #a2a9b1;
            padding: 1rem 0;
        }
        
        .nav {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 600;
            color: #000;
            text-decoration: none;
        }
        
        .search-bar {
            flex: 1;
            max-width: 500px;
            margin: 0 2rem;
        }
        
        .search-bar input {
            width: 100%;
            padding: 0.5rem 1rem;
            border: 1px solid #a2a9b1;
            border-radius: 2px;
            font-size: 0.9rem;
        }
        
        .container {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 2rem;
            display: grid;
            grid-template-columns: 250px 1fr;
            gap: 2rem;
        }
        
        .sidebar {