# Исходный код программы

Ниже представлен полный листинг программы на JavaScript (с использованием библиотеки Leaflet).

<pre><code class="html">
 const cities = {
            "Москва": [55.7558, 37.6173],
            "Санкт-Петербург": [59.9343, 30.3351],
            "Новосибирск": [55.0084, 82.9357],
            "Екатеринбург": [56.8389, 60.6057],
            "Казань": [55.7963, 49.1088],
            "Нижний Новгород": [56.3269, 44.0059],
            "Челябинск": [55.1644, 61.4368],
            "Омск": [54.9885, 73.3242],
            "Самара": [53.1959, 50.1002],
            "Ростов-на-Дону": [47.2357, 39.7015],
            "Уфа": [54.7388, 55.9721],
            "Красноярск": [56.0153, 92.8932],
            "Воронеж": [51.6608, 39.2003],
            "Пермь": [58.0105, 56.2502],
            "Волгоград": [48.7071, 44.5169],
            "Владивосток": [43.1198, 131.8869],
            "Хабаровск": [48.4827, 135.0838],
            "Иркутск": [52.2864, 104.2807],
            "Ярославль": [57.6261, 39.8845],
            "Махачкала": [42.9764, 47.5024]
        };

        const map = L.map('map').setView([60, 90], 3);
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '© OpenStreetMap'
        }).addTo(map);

        const selectFrom = document.getElementById('city-from');
        const selectTo = document.getElementById('city-to');
        for (let city in cities) {
            selectFrom.innerHTML += `<option value="${city}">${city}</option>`;
            selectTo.innerHTML += `<option value="${city}">${city}</option>`;
        }
        selectFrom.value = "Москва";
        selectTo.value = "Владивосток";

        let routeLayer = L.layerGroup().addTo(map);

        function getDistance(lat1, lon1, lat2, lon2) {
            const R = 6371; 
            const dLat = (lat2 - lat1) * Math.PI / 180;
            const dLon = (lon2 - lon1) * Math.PI / 180;
            const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
                      Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
                      Math.sin(dLon/2) * Math.sin(dLon/2);
            const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
            return R * c;
        }

        function calculateRoute() {
            const from = selectFrom.value;
            const to = selectTo.value;

            routeLayer.clearLayers();

            if (from === to) {
                alert("Выберите разные города!");
                return;
            }

            const coordFrom = cities[from];
            const coordTo = cities[to];

            const dist = getDistance(coordFrom[0], coordFrom[1], coordTo[0], coordTo[1]);
            document.getElementById('result').innerText = `Расстояние: ${Math.round(dist)} км`;

            L.marker(coordFrom).addTo(routeLayer).bindPopup(`<b>${from}</b>`).openPopup();
            L.marker(coordTo).addTo(routeLayer).bindPopup(`<b>${to}</b>`);

            const latlngs = [coordFrom, coordTo];
            L.polyline(latlngs, {color: 'red', weight: 3, dashArray: '10, 10'}).addTo(routeLayer);

            map.fitBounds(latlngs, { padding: [50, 50] });
        }
        calculateRoute();
</code></pre>