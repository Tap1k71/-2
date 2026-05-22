# -2
Всего наилучшего 
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Каталог путешествий</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
            background: #f0f4f8;
            padding: 40px 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        h1 {
            text-align: center;
            color: #1e3c72;
            margin-bottom: 30px;
            font-size: 2.5rem;
        }

        /* Форма добавления */
        .add-form {
            background: white;
            padding: 24px;
            border-radius: 16px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            margin-bottom: 30px;
        }

        .form-group {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }

        .add-form input,
        .add-form textarea {
            padding: 12px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            font-size: 14px;
            font-family: inherit;
        }

        .add-form input {
            flex: 1;
            min-width: 150px;
        }

        .add-form textarea {
            flex: 2;
            min-width: 200px;
            resize: vertical;
        }

        .add-form button {
            background: #1e3c72;
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.2s;
        }

        .add-form button:hover {
            background: #0f2b4f;
        }

        /* Фильтр */
        .filter-section {
            background: white;
            padding: 16px 24px;
            border-radius: 12px;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }

        .filter-section label {
            font-weight: bold;
            color: #1e3c72;
        }

        .filter-section select {
            padding: 8px 16px;
            border-radius: 8px;
            border: 1px solid #cbd5e1;
            font-size: 14px;
            background: white;
            cursor: pointer;
        }

        /* Сетка карточек */
        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 24px;
        }

        /* Карточка путешествия */
        .travel-card {
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .travel-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 8px 24px rgba(0,0,0,0.12);
        }

        .card-content {
            padding: 20px;
        }

        .country-badge {
            display: inline-block;
            background: #e0f2fe;
            color: #0369a1;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
            margin-bottom: 12px;
        }

        .travel-card h3 {
            font-size: 1.5rem;
            color: #0f172a;
            margin-bottom: 8px;
        }

        .travel-card p {
            color: #475569;
            line-height: 1.5;
            margin: 12px 0;
        }

        .like-button {
            display: flex;
            align-items: center;
            gap: 8px;
            background: #f1f5f9;
            border: none;
            padding: 8px 16px;
            border-radius: 40px;
            cursor: pointer;
            font-size: 14px;
            font-weight: bold;
            transition: all 0.2s;
            margin-top: 12px;
        }

        .like-button:hover {
            background: #fee2e2;
            color: #dc2626;
        }

        .like-button:active {
            transform: scale(0.96);
        }

        .like-count {
            font-size: 16px;
        }

        .empty-state {
            text-align: center;
            padding: 60px;
            background: white;
            border-radius: 16px;
            color: #64748b;
        }

        hr {
            margin: 8px 0;
            border-color: #e2e8f0;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>✈️ Каталог путешествий</h1>

        <!-- Форма добавления нового путешествия -->
        <div class="add-form">
            <h3 style="margin-bottom: 16px;">✨ Добавить новое путешествие</h3>
            <div class="form-group">
                <input type="text" id="countryInput" placeholder="Страна, например: Италия" required>
                <input type="text" id="titleInput" placeholder="Название, например: Римские каникулы" required>
                <textarea id="descInput" placeholder="Краткое описание..." rows="2" required></textarea>
                <button id="addBtn">➕ Добавить</button>
            </div>
        </div>

        <!-- Фильтр по стране -->
        <div class="filter-section">
            <label>🌍 Фильтр по стране:</label>
            <select id="countryFilter">
                <option value="all">Все страны</option>
            </select>
        </div>

        <!-- Список карточек -->
        <div id="cardsContainer" class="cards-grid"></div>
    </div>

    <script>
        // Начальные данные (5 путешествий для примера)
        let travels = [
            { id: 1, country: "Италия", title: "Романтическая Венеция", description: "Прогулка на гондоле по каналам и ужин при свечах", likes: 24 },
            { id: 2, country: "Япония", title: "Сакура в Токио", description: "Цветение сакуры и традиционные чайные церемонии", likes: 42 },
            { id: 3, country: "Франция", title: "Парижская сказка", description: "Эйфелева башня, Лувр и круассаны по утрам", likes: 37 },
            { id: 4, country: "Турция", title: "Стамбул", description: "Грандиозные мечети и восточные базары", likes: 18 },
            { id: 5, country: "Таиланд", title: "Пхукет", description: "Белые пляжи и бирюзовое море", likes: 31 }
        ];

        // DOM элементы
        const cardsContainer = document.getElementById('cardsContainer');
        const countryFilter = document.getElementById('countryFilter');
        const countryInput = document.getElementById('countryInput');
        const titleInput = document.getElementById('titleInput');
        const descInput = document.getElementById('descInput');
        const addBtn = document.getElementById('addBtn');

        // Функция обновления списка стран в фильтре
        function updateFilterOptions() {
            const uniqueCountries = [...new Set(travels.map(t => t.country))];
            const currentValue = countryFilter.value;
            
            // Сохраняем выбранное значение, если оно ещё существует
            countryFilter.innerHTML = '<option value="all">Все страны</option>';
            uniqueCountries.forEach(country => {
                const option = document.createElement('option');
                option.value = country;
                option.textContent = country;
                countryFilter.appendChild(option);
            });
            
            // Восстанавливаем выбранное значение, если оно есть в списке
            if (currentValue !== 'all' && uniqueCountries.includes(currentValue)) {
                countryFilter.value = currentValue;
            } else if (currentValue !== 'all') {
                countryFilter.value = 'all';
            }
        }

        // Функция отрисовки карточек с учетом фильтра
        function renderCards() {
            const selectedCountry = countryFilter.value;
            
            // Фильтрация
            let filteredTravels = travels;
            if (selectedCountry !== 'all') {
                filteredTravels = travels.filter(t => t.country === selectedCountry);
            }
            
            // Очистка контейнера
            cardsContainer.innerHTML = '';
            
            // Если нет путешествий
            if (filteredTravels.length === 0) {
                cardsContainer.innerHTML = '<div class="empty-state">😔 Нет путешествий. Добавьте первое!</div>';
                return;
            }
            
            // Создание карточек
            filteredTravels.forEach(travel => {
                const card = document.createElement('div');
                card.className = 'travel-card';
                card.innerHTML = `
                    <div class="card-content">
                        <div class="country-badge">📍 ${escapeHtml(travel.country)}</div>
                        <h3>${escapeHtml(travel.title)}</h3>
                        <p>${escapeHtml(travel.description)}</p>
                        <hr>
                        <button class="like-button" data-id="${travel.id}">
                            ❤️ <span class="like-count">${travel.likes}</span> нравится
                        </button>
                    </div>
                `;
                cardsContainer.appendChild(card);
            });
            
            // Добавляем обработчики на кнопки "Нравится"
            document.querySelectorAll('.like-button').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    e.stopPropagation();
                    const id = parseInt(btn.dataset.id);
                    likeTravel(id);
                });
            });
        }

        // Функция защиты от XSS
        function escapeHtml(str) {
            if (!str) return '';
            return str
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        // Функция добавления лайка
        function likeTravel(id) {
            travels = travels.map(travel => {
                if (travel.id === id) {
                    return { ...travel, likes: travel.likes + 1 };
                }
                return travel;
            });
            renderCards(); // Перерисовываем
        }

        // Функция добавления нового путешествия
        function addTravel() {
            const country = countryInput.value.trim();
            const title = titleInput.value.trim();
            const description = descInput.value.trim();
            
            // Валидация
            if (!country || !title || !description) {
                alert('Пожалуйста, заполните все поля!');
                return;
            }
            
            // Создаем новое путешествие
            const newTravel = {
                id: Date.now(), // уникальный ID
                country: country,
                title: title,
                description: description,
                likes: 0
            };
            
            travels.push(newTravel);
            
            // Очищаем форму
            countryInput.value = '';
            titleInput.value = '';
            descInput.value = '';
            
            // Обновляем фильтр и карточки
            updateFilterOptions();
            renderCards();
            
            // Небольшой фидбек
            alert(`✅ Путешествие "${title}" добавлено!`);
        }

        // Обработчик изменения фильтра
        countryFilter.addEventListener('change', () => {
            renderCards();
        });
        
        // Обработчик кнопки добавления
        addBtn.addEventListener('click', addTravel);
        
        // Добавление по Enter в любом поле (удобство)
        [countryInput, titleInput, descInput].forEach(input => {
            input.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    addTravel();
                }
            });
        });
        
        // Инициализация приложения
        updateFilterOptions();
        renderCards();
    </script>
</body>
</html>
