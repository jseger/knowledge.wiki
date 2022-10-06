**1. vite.config.js**
```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: [
                'resources/routes/**',
                'routes/**',
                'resources/views/**',
            ],
        }),
    ],
});
```

You must instantiate Vite.  Simply call ```@vite('resources/js/app.js')``` in your blade file.

**2. Start your app server**
```
php artisan serve
```

**3. Start the dev server for hot reload**
```
npm run vite
```
