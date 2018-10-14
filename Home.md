Welcome to the CheckPointsYMJS wiki!

Скрипт формирования маршруте на основе Yandex.Maps. 
Используемые инструменты:
Yandex.Maps
jQuey
jQueryUI

Инструкция по установке:
Скачать, запустить index.html.
Центр карты можно задать в файле js/site.js на 63 строке в параметре center.
Добавление точек маршрута по нажатию Enter.
Порядок точек можно менять перетаскиванием внутри списка. 
Положение точек можно менять перетаскиванием по карте.

Дизайн минимальный. для установки в свой проект необходимо подключить следующие скрипты:
API Yandex.Maps
`<script src="https://api-maps.yandex.ru/2.1/?lang=ru_RU" type="text/javascript"></script>`
JQuery
`<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js"></script>`
JQueryUI
`<script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"></script>`
Сам скрипт маршрута(имя при добавлении в свой проект лучше сменить)
`<script type="text/javascript" src="./js/site.js"></script>`
Таблицу стилей
`<link href="./css/style.css" rel="stylesheet">`
и блок html кода
`
<div class="content">
				<div class="map-controls">
					<input id="pointName" type="text" name="pointName">
					<div class="clear"></div>
					<ul id="points-container"></ul>
					<div class="clear"></div>
					<div class="error-container"></div>
				</div>
				<div id="map">
					<div class="pointer">+</div>
				</div>
				
			</div>
`

