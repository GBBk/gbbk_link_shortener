# Acortador de links

Aplicación web para crear enlaces cortos con código QR y ver estadísticas de cada enlace.

## Funcionalidades

- Crea enlaces cortos con código aleatorio o con una URL personalizada.
- Genera un código QR por enlace y lo guarda en Supabase Storage.
- Redirige desde el enlace corto a la URL original y registra cada clic.
- Panel de estadísticas por enlace: clics por dispositivo y por ubicación, con gráficos en Recharts.
- Registro, inicio de sesión y foto de perfil con Supabase.

## Stack

React · TypeScript · Vite · Supabase (Auth, base de datos y Storage) · Tailwind CSS · shadcn/ui · Recharts · React Router

## Cómo correrlo

```bash
npm install
cp .env.example .env   # completar con la URL y la clave pública de tu proyecto de Supabase
npm run dev
```

## Autor

Benjamín Bernardi Gimenez · [GitHub](https://github.com/GBBk)
