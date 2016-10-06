Скрипт имеет API для работы с внешними скриптами и приложениями.<br>
Для регистрации API необходимо добавить в Ваш скрипт следующий код:

```js
function getDollchanAPI() {
	return new Promise((resolve, reject) => {
		var onmessage = ({ data, ports }) => {
			if(ports && ports.length == 1 && data == 'de-answer-api-message') {
				clearTimeout(to);
				document.defaultView.removeEventListener('message', onmessage);
				resolve(ports[0]);
			}
		};
		document.defaultView.addEventListener('message', onmessage);
		document.defaultView.postMessage('de-request-api-message', '*');
		var to = setTimeout(() => {
			document.defaultView.removeEventListener('message', onmessage);
			reject();
		}, 5000);
	});
}

function runAPI() {
	getDollchanAPI().then(port => {
		port.onmessage = ({ data }) => {
			switch(data.name) {
				case 'registerapi':
					for(let key in data.data) {
						if(data.data[key]) {
							console.log(`API ${ key } зарегистрирован.`);
						} else {
							console.log(`API ${ key } недоступен.`);
						}
					}
					break;
				case 'newpost':
					console.log('Новые посты: ', data.data);
					break;
			}
		};
		port.postMessage({ name: 'registerapi', data: ['newpost'] });
	}).catch(() => console.log('Старая версия куклы без поддержки АПИ.'));
}

setTimeout(runAPI, 0);
```

Если у вас стоит куклоскрипт, то вы увидите в консоли список поддерживаемых API. Например,

```
API newpost зарегистрирован.
```

Если у вас стоит куклоскрипт старой версии, либо он отключен, то в консоли вы увидите:

```
Старая версия куклы без поддержки АПИ.
```

## Список API

### 1. `newpost` &mdash; новые посты

Ключ `newpost` позволит вашему приложению отслеживать появление новых постов.
API возвратит объект, содержащий массив с номерами новых постов:

```js
				case 'newpost':
					console.log('Новые посты: ', data.data);
					break;
```

при появлении новых постов в консоли будет выводиться сообщение вида:

```
Новые посты:  Array [ 18649619, 18649619 ]
```