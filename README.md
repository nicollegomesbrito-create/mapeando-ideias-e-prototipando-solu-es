# mapeando-ideias-e-prototipando-solu-es<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EstudoApp - Protótipo</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f2f5;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }
        .app-container {
            background-color: #ffffff;
            width: 360px;
            border-radius: 20px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            padding: 20px;
        }
        h1 {
            color: #4a00e0;
            font-size: 24px;
            text-align: center;
        }
        .task-list {
            list-style: none;
            padding: 0;
        }
        .task-item {
            background-color: #f8f9fa;
            padding: 12px;
            margin-bottom: 10px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            border-left: 5px solid #4a00e0;
        }
        .task-item input {
            margin-right: 15px;
        }
        .btn-add {
            background-color: #4a00e0;
            color: white;
            border: none;
            width: 100%;
            padding: 10px;
            border-radius: 10px;
            font-weight: bold;
            cursor: pointer;
        }
    </style>
</head>
<body>

<div class="app-container">
    <h1>EstudoApp 🚀</h1>
    <p style="text-align: center; color: #666;">Minhas Tarefas de Hoje</p>
    
    <ul class="task-list">
        <li class="task-item">
            <input type="checkbox"> <span>Estudar para a prova de História</span>
        </li>
        <li class="task-item">
            <input type="checkbox"> <span>Terminar slides do Canva</span>
        </li>
        <li class="task-item">
            <input type="checkbox"> <span>Pesquisa de Geografia</span>
        </li>
    </ul>

    <button class="btn-add" onclick="alert('Funcionalidade de adicionar nova tarefa em desenvolvimento!')">
        + Nova Tarefa
    </button>
</div>

</body>
</html>
