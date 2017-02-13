[[Read in English](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/Dollchan-API-en)]

Скрипт имеет API для работы с внешними скриптами и приложениями.<br>
Для регистрации API необходимо добавить в Ваш скрипт следующий код:

```js
function getDollchanAPI() {
	return new Promise((resolve, reject) => {
		const dw = document.defaultView;
		const onmessage = ({ data, ports }) => {
			if(ports && ports.length === 1 && data === 'de-answer-api-message') {
				clearTimeout(to);
				dw.removeEventListener('message', onmessage);
				resolve(ports[0]);
			}
		};
		dw.addEventListener('message', onmessage);
		dw.postMessage('de-request-api-message', '*');
		const to = setTimeout(() => {
			dw.removeEventListener('message', onmessage);
			reject();
		}, 5e3);
	});
}

function runAPI() {
	getDollchanAPI().then(port => {
		port.onmessage = ({ data }) => {
			switch(data.name) {
				case 'registerapi':
					for(let key in data.data) {
						console.log(`API ${ key } ${
							data.data[key] ? 'зарегистрирован' : 'недоступен' }.`);
					}
					break;
				case 'newpost':
					console.log('Новые посты: ', data.data);
					break;
			 /* case '...': */
			}
		};
		port.postMessage({ name: 'registerapi', data: ['newpost'] });
	 /* port.postMessage({ name: 'registerapi', data: ['...'] }); */
	}).catch(() => console.log('Старая версия куклы без поддержки API.'));
}

setTimeout(runAPI, 0);
```

Событие `onmessage` в функции `runAPI` будет возвращать объект `data` со следующими полями:

* `data.name` &mdash; имя события,
* `data.data` &mdash; данные, переданные событием.

Если у вас стоит куклоскрипт, то при запуске вы увидите в консоли список поддерживаемых API. Например,

```
API newpost зарегистрирован.
```

Если у вас стоит куклоскрипт старой версии, либо он отключен, то в консоли вы увидите:

```
Старая версия куклы без поддержки API.
```

## Список API

### 1. `newpost` &mdash; новые посты

Событие с этим именем позволит вашему приложению отслеживать появление новых постов, которые добавляет на страницу куклоскрипт. API возвратит поле `data` с массивом номеров новых постов. Пример:

```js
	case 'newpost':
		console.log('Новые посты: ', data.data);
		/* ваш код */
		break;
```

При появлении новых постов в консоли будет выводиться сообщение вида:

```
Новые посты:  Array [ 18649619, 18649619 ]
```

Вместо `console.log` добавьте Ваш код, который будет обрабатывать массив `data.data`.

### 2. `expandmedia` &mdash; раскрытие картинок/webm

Это событие отслеживает момент разворачивания jpg/png/gif/webm/mp4 по центру или в посте. API возвратит поле `data` с атрибутом `src` картинки/видео. Пример:

```js
	case 'expandmedia':
		const src = data.data;
		const ext = src.split('.').pop();
		console.log(ext + ' открыт:', src);
		/* ваш код */
		break;
```

При раскрытии картинок/webm'ок в консоли будет выводиться сообщение вида:

```
jpg открыт: /b/src/146459420/14869184607150.jpg
png открыт: /b/src/146574543/14869060587720.png
webm открыт: /b/src/146584803/14869150047100.webm
```

Ваш код может обрабатывать только определенный контент, анализируя расширение файла, например:

```js
	if(ext === 'webm') {
		const webmEl = document.querySelector(`video[src="${ src }"]`);
		/* обработка webm-файла */
	}
```