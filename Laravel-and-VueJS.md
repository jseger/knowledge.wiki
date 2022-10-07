## How To Install Vue 3 in Laravel 9 with Vite

### In this document
- Install laravel 9 App
- Install NPM Dependencies
- Install Vue 3
- Update vite.config.js
- Compile the assets
- Create Vue 3 App
- Create Vue 3 Component
- Connect Vue 3 Component with Laravel blade file and use vite directive to add assets.
- Update Laravel Routes
- Start The Local Server

## 1. Create Laravel App

```composer create-project --prefer-dist laravel/laravel:^9.0 laravel9-vue3-vite```

or

```laravel new laravel9-vue3-vite```

## 2. Install NPM Dependencies

```npm install```

## 3. Install Vue3

```npm install vue@next vue-loader@next```

## 4. Install vitejs/plugin-vue plugin

```npm install @vitejs/plugin-vue```

## 4.1 Configure vite.config.js

```js
//vite.config.js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue'


export default defineConfig({
    plugins: [
        vue(),
        laravel([
            'resources/css/app.css',
            'resources/js/app.js',
        ]),
    ],
});
```

## 4.2 Start Vite Dev Server

```npm run dev```

## 5. Create Vue 3 App

 ```js
// resources/js/app.js
require('./bootstrap');

import {createApp} from 'vue'

import App from './App.vue'

createApp(App).mount("#app")
```

## 5.1 Create Vue Component

**resource/js/App.vue**
```html
<template>
    Hello from App.vue
</template>
```

## 6. Load Vue into blade file

**resource/views/app.blade.php**
```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<title>How To Install Vue 3 in Laravel 9 with Vite</title>

	@vite('resources/css/app.css')
</head>
<body>
	<div id="app"></div>

	@vite('resources/js/app.js')
</body>
</html>
```

## 6.1 Update Route

**routes/web.php**
```php
Route::get('/', function () {
    return view('app');
});
```

## 6.2 Update .env file

```
APP_URL=http://localhost:8000
```

## 7. Start Server

```php artisan serve```