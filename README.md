# BRIGADA-DE-COCINA
Juego educativo para ejercitar el idioma francés
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Juego Educativo: Brigade de Cuisine</title>
    <style>
        body {
            background-color: #f0f8ff;
            font-family: Arial, sans-serif;
            color: #333;
            text-align: center;
        }
        h1 {
            font-family: 'Comic Sans MS', cursive;
            font-size: 36px;
            color: #ff4500;
        }
        #organigram {
            position: relative;
            margin: 20px auto;
            width: 90%;
        }
        .row {
            display: flex;
            justify-content: center;
            margin-bottom: 20px;
        }
        .drop-zone {
            background-color: #add8e6;
            border: 2px dashed #4682b4;
            padding: 10px;
            margin: 0 10px;
            width: 150px;
            text-align: center;
            font-size: 18px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        .drop-zone img {
            width: 80px;
            height: 80px;
            display: block;
            margin: 0 auto 10px;
        }
        .slot {
            min-height: 30px;
            background-color: white;
            border: 1px solid #ccc;
            margin-top: 10px;
            font-size: 20px;
            color: #00008b;
            font-weight: bold;
        }
        #labels {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            margin: 50px auto;
            width: 80%;
        }
        .label {
            background-color: #ffff00;
            border: 1px solid #000;
            padding: 10px;
            margin: 5px;
            cursor: move;
            font-size: 20px;
            color: #0000ff;
            border-radius: 5px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }
        #restart {
            background-color: #32cd32;
            color: white;
            font-size: 24px;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-bottom: 20px;
        }
        #restart:hover {
            background-color: #228b22;
        }
        @keyframes correct {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>
    <h1>Indiquez la bonne réponse</h1>
    <canvas id="lines" style="position: absolute; top: 0; left: 0; z-index: -1; pointer-events: none;"></canvas>
    <div id="organigram">
        <div class="row">
            <div class="drop-zone" data-role="exécutif chef">
                <img src="https://static.vecteezy.com/system/resources/previews/002/735/004/non_2x/executive-chef-serving-food-illustration-vector.jpg">
                <p>Jefe ejecutivo de la cocina, responsable general.</p>
                <div class="slot"></div>
            </div>
        </div>
        <div class="row">
            <div class="drop-zone" data-role="aboyeur">
                <img src="https://lookaside.fbsbx.com/lookaside/crawler/media/?media_id=3664637793630618">
                <p>Expedidor, anuncia y coordina los pedidos.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="chef de cuisine">
                <img src="https://img.freepik.com/premium-vector/vector-illustration-chef-s-kitchen-cooking-restaurant-kitchen-head-chef-hospitality-roasting-pan_469123-407.jpg">
                <p>Jefe de cocina, dirige las operaciones diarias.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="communard">
                <img src="https://c8.alamy.com/comp/RJN1R6/the-vector-illustration-shows-a-male-chef-and-student-who-he-teaches-to-cook-RJN1R6.jpg">
                <p>Cocinero del personal, prepara comidas para el equipo.</p>
                <div class="slot"></div>
            </div>
        </div>
        <div class="row">
            <div class="drop-zone" data-role="sous-chef">
                <img src="https://www.shutterstock.com/image-vector/sous-chef-isolated-cartoon-vector-260nw-2513317887.jpg">
                <p>Subjefe de cocina, asiste al jefe.</p>
                <div class="slot"></div>
            </div>
        </div>
        <div class="row">
            <div class="drop-zone" data-role="chefs de partie">
                <img src="https://cdni.iconscout.com/illustration/premium/thumb/male-chef-making-mexican-dish-at-restaurant-illustration-svg-download-png-9315410.png">
                <p>Jefes de partida, supervisan secciones específicas.</p>
                <div class="slot"></div>
            </div>
        </div>
        <div class="row" style="justify-content: space-around;">
            <div class="drop-zone" data-role="saucier">
                <img src="https://www.shutterstock.com/image-illustration/3d-render-happy-chef-cooking-260nw-2665017581.jpg">
                <p>Encargado de salsas y fondos.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="rôtisseur">
                <img src="https://thumbs.dreamstime.com/b/chef-roast-chicken-134825079.jpg">
                <p>Encargado de asados y parrillas.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="poissonnier">
                <img src="https://thumbs.dreamstime.com/z/happy-cartoon-japan-fishmonger-show-his-big-fish-236706973.jpg">
                <p>Encargado de pescados y mariscos.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="entremétier">
                <img src="https://cdn.shopify.com/s/files/1/0272/0432/1337/files/Chef_Preparing_Vegetable_Dish_on_Tree_Slab_480x480.jpg?v=1640238200">
                <p>Encargado de verduras, sopas y guarniciones.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="garde-manger">
                <img src="https://media.licdn.com/dms/image/v2/C5612AQHFO9ESwn5hhg/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1520185803148?e=1762992000&v=beta&t=8fjNBxAFz2Zvjh3-83LB3Mle2Ncpey0PqG6RX8KhHRk">
                <p>Encargado de platos fríos, ensaladas y aperitivos.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="pâtissier">
                <img src="https://freevector-images.s3.amazonaws.com/uploads/vector/preview/130618/vecteezyCharacter-focused-illustration-PatissierAS0622_REV_generated.jpg">
                <p>Encargado de pastelería y postres.</p>
                <div class="slot"></div>
            </div>
        </div>
        <div class="row">
            <div class="drop-zone" data-role="commis">
                <img src="https://media.istockphoto.com/id/1084843620/vector/junior-chef.jpg?s=612x612&w=0&k=20&c=_E1keeJBECE82IHOF4sV8CvrR7Wwo8NFN08CV6cbYlk=">
                <p>Ayudantes junior de los chefs.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="apprentis">
                <img src="https://www.shutterstock.com/image-vector/restaurant-cooking-master-class-culinary-260nw-1804021201.jpg">
                <p>Aprendices en formación.</p>
                <div class="slot"></div>
            </div>
            <div class="drop-zone" data-role="plongeur">
                <img src="https://www.shutterstock.com/image-photo/indoor-photo-asian-restaurant-dishwasher-600w-2545329243.jpg">
                <p>Lavaplatos, responsable de la limpieza.</p>
                <div class="slot"></div>
            </div>
        </div>
    </div>
    <div id="labels"></div>
    <button id="restart">Reiniciar</button>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const labelsContainer = document.getElementById('labels');
            const dropZones = document.querySelectorAll('.drop-zone');
            const canvas = document.getElementById('lines');
            const ctx = canvas.getContext('2d');
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            const message = document.createElement('div');
            message.style.position = 'fixed';
            message.style.top = '50%';
            message.style.left = '50%';
            message.style.transform = 'translate(-50%, -50%)';
            message.style.padding = '20px';
            message.style.background = 'white';
            message.style.border = '2px solid black';
            message.style.fontSize = '30px';
            message.style.zIndex = '10';
            message.style.display = 'none';
            message.style.borderRadius = '10px';
            message.style.boxShadow = '0 4px 8px rgba(0,0,0,0.2)';
            document.body.appendChild(message);

            const roles = ['exécutif chef', 'chef de cuisine', 'sous-chef', 'aboyeur', 'communard', 'chefs de partie', 'saucier', 'rôtisseur', 'poissonnier', 'entremétier', 'garde-manger', 'pâtissier', 'plongeur', 'apprentis', 'commis'];
            roles.sort(() => Math.random() - 0.5);

            roles.forEach(role => {
                const label = document.createElement('div');
                label.className = 'label';
                label.textContent = role;
                label.draggable = true;
                label.dataset.role = role;
                label.addEventListener('dragstart', e => {
                    e.dataTransfer.setData('text/plain', role);
                });
                labelsContainer.appendChild(label);
            });

            dropZones.forEach(zone => {
                zone.addEventListener('dragover', e => e.preventDefault());
                zone.addEventListener('drop', e => {
                    e.preventDefault();
                    const role = e.dataTransfer.getData('text/plain');
                    if (zone.dataset.role === role) {
                        const slot = zone.querySelector('.slot');
                        slot.textContent = role;
                        const dragged = Array.from(labelsContainer.children).find(l => l.dataset.role === role);
                        if (dragged) dragged.remove();
                        message.textContent = 'Très bien!';
                        message.style.color = 'green';
                        message.style.display = 'block';
                        setTimeout(() => message.style.display = 'none', 2000);
                        zone.style.animation = 'correct 1s';
                    } else {
                        message.textContent = 'Essayer encore';
                        message.style.color = 'red';
                        message.style.display = 'block';
                        setTimeout(() => message.style.display = 'none', 2000);
                    }
                });
            });

            const connections = [
                ['exécutif chef', 'chef de cuisine'],
                ['chef de cuisine', 'aboyeur'],
                ['chef de cuisine', 'communard'],
                ['chef de cuisine', 'sous-chef'],
                ['sous-chef', 'chefs de partie'],
                ['chefs de partie', 'saucier'],
                ['chefs de partie', 'rôtisseur'],
                ['chefs de partie', 'poissonnier'],
                ['chefs de partie', 'entremétier'],
                ['chefs de partie', 'garde-manger'],
                ['chefs de partie', 'pâtissier'],
                ['chefs de partie', 'apprentis'],
                ['apprentis', 'commis'],
                ['apprentis', 'plongeur']
            ];

            ctx.strokeStyle = '#4682b4';
            ctx.lineWidth = 2;
            connections.forEach(([parent, child]) => {
                const p = document.querySelector(`[data-role="${parent}"]`).getBoundingClientRect();
                const c = document.querySelector(`[data-role="${child}"]`).getBoundingClientRect();
                ctx.beginPath();
                ctx.moveTo(p.left + p.width / 2, p.top + p.height / 2);
                ctx.lineTo(c.left + c.width / 2, c.top + c.height / 2);
                ctx.stroke();
            });

            const restart = document.getElementById('restart');
            restart.addEventListener('click', () => location.reload());
        });
    </script>
</body>
</html>
