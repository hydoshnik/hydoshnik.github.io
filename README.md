<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Город Гандониовка — городская хроника</title>
<style>
:root{--ink:#25251f;--muted:#77766d;--paper:#f3f0e7;--card:#fffdf7;--line:#d8d2c4;--red:#8c3029;--dark:#20231f}
*{box-sizing:border-box} body{margin:0;background:var(--paper);color:var(--ink);font:16px/1.6 Georgia,"Times New Roman",serif}
header{background:var(--dark);color:#f5f0e5;padding:42px 22px 30px;border-bottom:5px solid var(--red)}
.wrap{max-width:1050px;margin:auto}.eyebrow{font:700 11px/1.4 Arial,sans-serif;letter-spacing:3px;text-transform:uppercase;color:#c7bca7}
h1{font-size:clamp(38px,7vw,68px);line-height:1;margin:13px 0 12px;font-weight:normal;letter-spacing:-2px}
.sub{color:#d1cbbb;max-width:620px;margin:0;font-size:17px}
nav{display:flex;gap:22px;flex-wrap:wrap;margin-top:27px;font:700 12px Arial,sans-serif;text-transform:uppercase;letter-spacing:1px}
nav a{color:#f5f0e5;text-decoration:none}nav a:hover{color:#e2a39b}
main{padding:38px 22px 70px}.intro{display:flex;justify-content:space-between;gap:25px;align-items:end;border-bottom:1px solid var(--line);padding-bottom:20px;margin-bottom:25px}
h2{font-size:30px;font-weight:normal;margin:0}.date{font:12px Arial,sans-serif;color:var(--muted);text-align:right}
.notice{background:#e8e1d3;border-left:3px solid var(--red);padding:13px 16px;margin:0 0 25px;color:#565349;font:13px/1.5 Arial,sans-serif}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px}
article{background:var(--card);border:1px solid var(--line);padding:23px 24px;position:relative;box-shadow:0 3px 12px #28231808}
.tag{font:700 10px Arial,sans-serif;letter-spacing:1.6px;text-transform:uppercase;color:var(--red)}
article h3{font-size:25px;line-height:1.15;font-weight:normal;margin:10px 0 5px}
.meta{font:12px Arial,sans-serif;color:var(--muted);margin-bottom:15px}
article p{margin:0 0 12px;color:#49483f}
.read{border:0;background:none;padding:7px 0 0;color:var(--red);font:700 12px Arial,sans-serif;text-transform:uppercase;letter-spacing:.7px;cursor:pointer}
.detail{display:none;margin-top:14px;padding-top:13px;border-top:1px solid var(--line);font-size:14px;color:#5a584f}.detail.open{display:block}
footer{background:var(--dark);color:#c9c4b8;padding:26px 22px;font:12px/1.6 Arial,sans-serif}
.foot{display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}
@media(max-width:680px){.grid{grid-template-columns:1fr}.intro{align-items:start;flex-direction:column}.date{text-align:left}}
</style>
</head>
<body>
<header>
 <div class="wrap">
  <div class="eyebrow">Официальная городская хроника · с 1897 года</div>
  <h1>Гандониовка</h1>
  <p class="sub">Тихий город. Странные истории. Память, которая остаётся.</p>
  <nav><a href="#chronicle">Городская хроника</a><a href="#about">О проекте</a><a href="#contacts">Контакты</a></nav>
 </div>
</header>
<main class="wrap" id="chronicle">
 <div class="intro"><h2>Памятные известия</h2><div class="date">СПЕЦИАЛЬНЫЙ ВЫПУСК<br>31 ДЕКАБРЯ 2026</div></div>
 <div class="notice">Гандониовка — вымышленный город, а все персонажи и события на этой странице придуманы для художественной ARG. Это не реальные сообщения о пропавших людях или умерших.</div>
 <section class="grid">
  <article>
   <div class="tag">Дело № 014 · Местонахождение неизвестно</div>
   <h3>Арсений, 13 лет</h3><div class="meta">Последний раз замечен во время игры с друзьями</div>
   <p>С глубокой тревогой сообщаем об исчезновении Арсения. При загадочных обстоятельствах связь с ним оборвалась, пока он играл в компьютерные игры вместе с друзьями.</p>
   <p>Обстоятельства произошедшего остаются невыясненными. История не окончена.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">В материалах дела не хватает одной детали: никто не может вспомнить, кто первым предложил начать последнюю партию.</div>
  </article>
  <article>
   <div class="tag">Памятная запись · 008</div>
   <h3>Николай Петрович, 67 лет</h3><div class="meta">Смотритель старой библиотеки</div>
   <p>Город вспоминает Николая Петровича — человека, который знал расположение каждой книги и никогда не закрывал библиотеку ровно в шесть.</p>
   <p>После его последней смены в журнале появилась запись, сделанная незнакомым почерком.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">«Вернулся не тот читатель», — гласила короткая строка. Сам журнал с тех пор хранится в закрытом архиве.</div>
  </article>
  <article>
   <div class="tag">Некролог · 003</div>
   <h3>Виктор «Пиксель» Орлов, 16 лет</h3><div class="meta">Местный чемпион по компьютерным играм</div>
   <p>С прискорбием сообщаем о кончине Виктора Орлова, известного жителям как Пиксель. Он прославился невероятной реакцией и привычкой говорить «ещё один раунд».</p>
   <p>Его последний матч так и не получил результата.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">На табло до сих пор отображается счёт 0:0. Сервер, по словам очевидцев, продолжает ждать игрока.</div>
  </article>
  <article>
   <div class="tag">Архивная заметка · 021</div>
   <h3>Мария Семёновна, 54 года</h3><div class="meta">Жительница улицы Туманной</div>
   <p>Мария Семёновна была известна соседям как человек, который каждое утро поливал цветы у подъезда, даже зимой.</p>
   <p>После её отъезда цветы продолжили расцветать — несмотря на мороз.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Соседи утверждают, что по утрам из её квартиры всё ещё слышно радио. Ключи никто не забирал.</div>
  </article>

  <article>
   <div class="tag">Дело № 027 · Исчезновение</div>
   <h3>Егор Мельников, 14 лет</h3><div class="meta">Последний раз видели у остановки «Старая мельница»</div>
   <p>Егор собирался домой после встречи с одноклассниками. Камера у остановки зафиксировала, как он посмотрел на расписание, хотя автобусы в тот вечер не ходили.</p>
   <p>В журнале остановки появилась новая строка: «Следующий — Егор».</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Некролог · 031</div>
   <h3>Анна Викторовна, 72 года</h3><div class="meta">Учительница музыки</div>
   <p>Несколько поколений жителей помнят Анну Викторовну по тихим урокам и старому пианино в кабинете. После её ухода в школе решили оставить инструмент на прежнем месте.</p>
   <p>Иногда по вечерам в пустом кабинете звучит одна и та же нота.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Дело № 033 · Не установлено</div>
   <h3>Максим «Мышь» Серов, 15 лет</h3><div class="meta">Участник школьного игрового клуба</div>
   <p>Максим пропал из общего голосового чата посреди обычного разговора. Его микрофон оставался включённым ещё несколько минут, но никто не услышал ни слова.</p>
   <p>Последняя запись в чате: «Вы тоже видите второго игрока?»</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Архивная запись · 036</div>
   <h3>Галина Ильинична, 61 год</h3><div class="meta">Бывшая почтальонша</div>
   <p>Галина Ильинична доставляла письма в каждый дом на улице Липовой. После её ухода жители продолжили получать открытки без адреса отправителя.</p>
   <p>На всех открытках стоит одна дата — завтрашняя.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Дело № 041 · Пропал без вести</div>
   <h3>Денис Ковалёв, 13 лет</h3><div class="meta">Исчез во время прогулки</div>
   <p>Денис вышел ненадолго проветриться и обещал вернуться к ужину. Домой он не пришёл, а его телефон позднее обнаружили на скамейке у парка.</p>
   <p>На экране телефона было открыто приложение погоды. Прогноз показывал «внутри помещения».</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Некролог · 044</div>
   <h3>Сергей Андреевич, 80 лет</h3><div class="meta">Часовщик</div>
   <p>Сергей Андреевич чинил часы на главной площади почти сорок лет. Город запомнил его как мастера, который никогда не торопился.</p>
   <p>После его последнего рабочего дня все часы на площади остановились на разном времени — кроме одних.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Заметка · 047</div>
   <h3>Ольга и Михаил Ветровы</h3><div class="meta">Жители дома № 9</div>
   <p>Семья Ветровых переехала из Гандониовки без предупреждения. Соседи говорят, что ночью в окнах их квартиры ещё долго горел свет.</p>
   <p>В почтовом ящике до сих пор лежат письма на имена людей, которых никто не знает.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Дело № 052 · Необычное происшествие</div>
   <h3>Илья Романов, 16 лет</h3><div class="meta">Участник радиокружка</div>
   <p>Илья занимался сборкой приёмников и однажды сообщил руководителю кружка, что поймал сигнал с местной частотой, хотя передатчик был отключён.</p>
   <p>В записи сигнала слышно перечисление фамилий жителей города.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Памятная запись · 055</div>
   <h3>Раиса Павловна, 69 лет</h3><div class="meta">Хозяйка цветочного киоска</div>
   <p>Раиса Павловна знала любимые цветы постоянных покупателей и всегда оставляла один букет для тех, кто не мог заплатить.</p>
   <p>На следующий день после закрытия киоска на прилавке появился свежий букет.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Дело № 058 · Местонахождение неизвестно</div>
   <h3>Кирилл Белов, 14 лет</h3><div class="meta">Последний раз замечен возле библиотеки</div>
   <p>Кирилл вернул книгу и вышел через главный вход. По словам библиотекаря, в журнале возврата его подпись появилась ещё раз — через час.</p>
   <p>Вторая подпись была написана зеркально.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Некролог · 061</div>
   <h3>Павел Николаевич, 58 лет</h3><div class="meta">Дежурный на железнодорожной станции</div>
   <p>Павел Николаевич много лет встречал ночные поезда. Он знал расписание наизусть и утверждал, что после полуночи прибывает состав, которого нет в документах.</p>
   <p>В официальном расписании этот поезд не значится. На платформе остались свежие следы.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Архивная заметка · 064</div>
   <h3>Тамара Сергеевна, 76 лет</h3><div class="meta">Хранительница городского музея</div>
   <p>Тамара Сергеевна собирала старые фотографии и рассказывала историю каждого здания. После её ухода одна фотография исчезла из экспозиции.</p>
   <p>На пустом месте в рамке теперь виден силуэт посетителя.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Дело № 069 · Последнее сообщение</div>
   <h3>Роман Грачёв, 15 лет</h3><div class="meta">Участник школьного чата</div>
   <p>Роман отправил в общий чат короткое сообщение: «Не открывайте групповую игру». Через минуту сообщение исчезло у всех участников.</p>
   <p>В истории уведомлений оно сохранилось, но вместо текста указано имя отправителя: «Гандониовка».</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Некролог · 072</div>
   <h3>Валентина Борисовна, 64 года</h3><div class="meta">Библиотекарь</div>
   <p>Валентина Борисовна помнила, кто и когда брал каждую книгу. Она всегда говорила, что некоторые истории лучше не дочитывать.</p>
   <p>Книга, которую она держала в руках в последний день, отсутствует в каталоге.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Дело № 075 · Пропал без вести</div>
   <h3>Артём Лисов, 13 лет</h3><div class="meta">Исчез после школьного мероприятия</div>
   <p>Артём задержался в школе, чтобы забрать забытый рюкзак. Дежурный утверждает, что видел его у выхода, но камеры не зафиксировали, как он покинул здание.</p>
   <p>В кабинете осталась открытая тетрадь с фразой: «Я уже был здесь завтра».</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Городская запись · 079</div>
   <h3>Нина и Борис Синицыны</h3><div class="meta">Семейная пара, дом на окраине</div>
   <p>Супруги Синицыны много лет жили у лесной дороги и редко появлялись в центре. Однажды их дом оказался заперт, хотя из трубы шёл дым.</p>
   <p>На снегу вокруг дома не было ни одного следа.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Дело № 083 · Неизвестный свидетель</div>
   <h3>Лев Данилов, 17 лет</h3><div class="meta">Наблюдатель городской метеостанции</div>
   <p>Лев сообщил о странном тумане, который двигался против ветра и не попадал на снимки приборов. После этого он перестал выходить на связь.</p>
   <p>В журнале наблюдений последняя строка гласит: «Туман смотрит в ответ».</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Памятная запись · 086</div>
   <h3>Эдуард Михайлович, 71 год</h3><div class="meta">Владелец кинотеатра «Рассвет»</div>
   <p>Эдуард Михайлович сохранял старые киноплёнки и устраивал бесплатные показы для школьников. Кинотеатр закрылся после его последнего сеанса.</p>
   <p>В кассовом отчёте значится один билет на фильм, которого никогда не снимали.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Дело № 091 · Не закрыто</div>
   <h3>Саша Климов, 14 лет</h3><div class="meta">Игрок городского компьютерного клуба</div>
   <p>Саша участвовал в турнире, когда на экране всех компьютеров одновременно появилось одинаковое приглашение. После этого его место осталось пустым.</p>
   <p>Название игры в протоколе турнира записано как «Ты уже здесь».</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
  <article>
   <div class="tag">Архивная запись · 094</div>
   <h3>Фёдор Семёнович, 83 года</h3><div class="meta">Последний сторож старой ратуши</div>
   <p>Фёдор Семёнович следил за зданием ратуши до самого закрытия. Он утверждал, что в подвале есть ещё один этаж, которого нет на планах.</p>
   <p>После закрытия ратуши ключ от подвала так и не нашли.</p>
   <button class="read" onclick="toggle(this)">Подробнее +</button>
   <div class="detail">Запись сохранена в городском архиве. Дополнительные сведения пока не опубликованы.</div>
  </article>
 </section>
 <section id="about" style="margin-top:42px;border-top:1px solid var(--line);padding-top:25px">
  <h2>О городской хронике</h2>
  <p style="max-width:700px;color:#5b594f">Этот сайт — часть вымышленной истории об одном небольшом городе, где официальные объявления постепенно становятся всё более странными. Читайте записи внимательно: иногда важные детали прячутся между строк.</p>
 </section>
</main>
<footer id="contacts"><div class="wrap foot"><span>© 2026 · Архив городской хроники Гандониовки</span><span>Все персонажи и события вымышлены · Контакт: архив@гандониовка.example</span></div></footer>
<script>
function toggle(btn){const panel=btn.nextElementSibling;const opened=panel.classList.toggle('open');btn.textContent=opened?'Скрыть −':'Подробнее +'}
</script>
</body></html>
