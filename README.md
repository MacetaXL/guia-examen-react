# Guía para tontos — Examen React (P2)

> **La regla de oro:** lo que la persona ESCRIBE o ELIGE → `useState`. Lo que viene de la API → `useEffect` + `fetch`. Lo que se ve en TODA la app (usuario logueado, historial, carrito) → **Context** + `localStorage`. Los nombres **NUNCA** de memoria: se copian del JSON, del `value` del contexto o del JS viejo.

**El examen siempre es lo mismo:** te dan una app hecha en JS "vanilla" (`index.html`, `js/*.js`) y un esqueleto React (`react/src`) con `TODO`. Tenés que pasar la app vieja a React. Esta guía es **un molde general**: el código está escrito con nombres genéricos (`items`, `item`, `ENDPOINT`...) y vos los reemplazás por los de tu parcial.

## Índice

0. [Antes de escribir: terminales y la tabla de huecos](#0-antes-de-escribir)
1. [`api/client.js` — el fetch reutilizable](#1-apiclientjs--el-fetch-reutilizable)
2. [`main.jsx` — envolver la app](#2-mainjsx--envolver-la-app)
3. [`App.jsx` — las rutas](#3-appjsx--las-rutas)
4. [Hook de la API — traer la lista](#4-hook-de-la-api--traer-la-lista)
5. [Tarjeta — una card](#5-tarjeta--una-card)
6. [Home — la lista (3 casos)](#6-home--la-lista-3-casos)
7. [Detalle — un item por id](#7-detalle--un-item-por-id)
8. [Contexto de LOGIN (AuthContext)](#8-contexto-de-login-authcontext)
9. [LoginForm](#9-loginform)
10. [Layout — header con login/usuario](#10-layout--header-con-loginusuario)
11. [Contexto de LISTA GUARDADA (historial, favoritos, carrito)](#11-contexto-de-lista-guardada-historial-favoritos-carrito)
12. [Formulario con `<select>` / buscador](#12-formulario-con-select--buscador)
13. [Traductor HTML/JS viejo → JSX](#13-traductor-htmljs-viejo--jsx)
14. [Cómo leer un error](#14-cómo-leer-un-error)
15. [Trampas que ya vi en los modelos](#15-trampas-que-ya-vi-en-los-modelos)
16. [Preguntas típicas de defensa](#16-preguntas-típicas-de-defensa)
17. [Checklist antes de entregar](#17-checklist-antes-de-entregar)

---

## 0. Antes de escribir

### 0a. Las terminales (siempre igual)

Necesitás **2 terminales** al mismo tiempo (en VS Code, el **+** de la terminal).

**Terminal 1 — la API:**

```bash
cd server
npm install
npm start
```

Tiene que decir algo como `corriendo en http://localhost:3000`. **No la cierres.**
(Si `npm start` no existe, mirá `server/package.json` → `"scripts"`, o hacé `node server.js`.)

**Terminal 2 — React:**

```bash
cd react
npm install
npm run dev
```

Abrí la URL que muestra (casi siempre `http://localhost:5173`).

> `No such file or directory` → escribí `ls` para ver cómo se llama la carpeta. Para subir una carpeta: `cd ..`.

### 0b. Mirá qué devuelve la API (LO MÁS IMPORTANTE)

Abrí en el navegador `http://localhost:3000/api/ENDPOINT` (el endpoint sale del README).

| Si empieza con... | Significa | En el código va |
|---|---|---|
| `[` | Lista directa | `setItems(data)` |
| `{ "algo": [` | La lista viene **adentro** de "algo" | `setItems(data.algo)` |
| `{ "PC": [...], "Xbox": [...] }` | Objeto agrupado (una lista por grupo) | Ver [Home caso C](#caso-c-la-api-ya-viene-agrupada-objeto) |

### 0c. Llená esta tabla en un papel ANTES de escribir

| Hueco | Dónde lo busco | Ejemplos de los modelos |
|---|---|---|
| Ruta lista | README → "Routing" | `/` |
| Ruta detalle | README → "Routing" | `/juegos/:id`, `/eventos/:id`, `/clases/:id`, `/clima/:id` |
| Otras rutas | README | `/recientes`, `/carrito`, `/favoritos` |
| Endpoint lista | README / `fetch` del JS viejo | `/videojuegos`, `/eventos`, `/clases`, `/ciudades` |
| Dónde está la lista | Paso 0b | `data`, `data.ciudades`, objeto por plataforma |
| Endpoint detalle | README | `/videojuegos/:id`, `/clases/:id` ... |
| ¿Hay login? | README | `POST /login` → sí. Usuarios en `data/usuarios.json` |
| Keys de localStorage | `localStorage.setItem(...)` en el JS viejo | `usuario` + `rol` / `user` + `isLoggedIn` / `historialConsultas` |
| ¿Se agrupa? | El JS viejo del catálogo | no / por plataforma / por categoría |
| Textos (títulos, errores, alerts) | `index.html` y JS viejo | Se copian **exactos** |

### 0d. El orden de trabajo

Después de **cada paso**: **Ctrl+S** y **mirá el navegador**. Si se rompió, arreglalo antes de seguir.

| # | Archivo | Cómo sé que anduvo |
|---|---|---|
| 1 | `api/client.js` | — |
| 2 | `main.jsx` | La página carga, no queda en blanco |
| 3 | `App.jsx` | `/cualquiercosa` muestra el 404 |
| 4 | hook de la API | — |
| 5 | Card | — |
| 6 | Home | Veo las tarjetas |
| 7 | Detalle | Click en tarjeta → detalle. Id inventado → "no encontrado" |
| 8–10 | Login (si hay) | Me logueo, F5 y sigo logueado, Salir funciona |
| 11 | Lista guardada (si hay) | Agrego, F5 y sigue; no se duplica |
| 17 | Checklist | Todo bien |

> **Truco Ctrl+H** (buscar y reemplazar en VS Code): pegás el molde y reemplazás `item` por `juego` / `clase` / `evento` en todo el archivo de una.

---

## 1. `api/client.js` — el fetch reutilizable

**De dónde sale:** la plantilla trae `API_BASE_URL`. La función es **siempre igual**: copiala tal cual.

```js
// TODAS las llamadas usan esta base URL
export const API_BASE_URL = "http://localhost:3000/api";

// apiFetch("/videojuegos")                         → GET
// apiFetch("/login", { method: "POST", body: ...}) → POST
export async function apiFetch(path, options = {}) {
  const response = await fetch(`${API_BASE_URL}${path}`, {
    headers: { "Content-Type": "application/json" }, // para mandar JSON
    ...options,                                       // method, body...
  });

  // fetch NO tira error con 404 o 401: hay que chequear "ok" a mano
  if (!response.ok) {
    throw new Error(`Error ${response.status}`); // ej: "Error 404"
  }

  return response.json(); // texto → objeto JS
}
```

> Si el esqueleto en vez de `api/client.js` trae `services/api.js` con funciones vacías (`getCiudades`, `getCiudad`), adentro de cada una va lo mismo:
>
> ```js
> export async function getItems() {
>   const res = await fetch(`${API_BASE}/ENDPOINT`);
>   if (!res.ok) throw new Error(`Error ${res.status}`);
>   const data = await res.json();
>   return data;          // o data.algo si la lista viene adentro
> }
>
> export async function getItem(id) {
>   const res = await fetch(`${API_BASE}/ENDPOINT/${id}`);
>   if (!res.ok) throw new Error(res.status === 404 ? "No encontrado" : `Error ${res.status}`);
>   return res.json();
> }
> ```

> **OJO:** si el JS viejo hace `fetch('/api/clases')` (sin `http://localhost:3000`), en React va **igual** con la URL completa. React corre en otro puerto (5173).

---

## 2. `main.jsx` — envolver la app

**De dónde sale:** la plantilla trae React, App e index.css. Vos agregás `BrowserRouter` y el Provider del contexto (si hay).

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";               // ← AGREGAR
import { AuthProvider } from "./context/AuthContext.jsx";      // ← AGREGAR (nombre de context/)
import App from "./App.jsx";
import "./index.css";

// Orden: BrowserRouter afuera → Provider → App adentro. UN SOLO <App />.
ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <BrowserRouter>
      <AuthProvider>
        <App />
      </AuthProvider>
    </BrowserRouter>
  </React.StrictMode>,
);
```

| Situación | Qué hacés |
|---|---|
| No hay contexto | Solo `BrowserRouter`, sin Provider |
| Dos contextos (login + carrito) | Uno adentro del otro: `<AuthProvider><CarritoProvider><App /></CarritoProvider></AuthProvider>` |
| `App.jsx` **ya tiene** `<BrowserRouter>` adentro | NO lo pongas de nuevo en main (dos Router = error) |

> Error **"may be used only in the context of a `<Router>`"** o **"debe usarse dentro de un `<...Provider>`"** → el problema está en ESTE archivo.

---

## 3. `App.jsx` — las rutas

**De dónde sale:** README → "Routing". `index.html` → `/`; `detalle.html?id=5` → `/detalle/5`.

```jsx
import { Routes, Route, Link } from "react-router-dom";
import { Layout } from "./components/Layout.jsx";
import { HomePage } from "./pages/HomePage.jsx";
import { ItemDetailPage } from "./pages/ItemDetailPage.jsx";

export default function App() {
  return (
    // Layout = header + footer; la página va en el medio
    <Layout>
      <Routes>
        <Route path="/" element={<HomePage />} />
        {/* :id = la parte que cambia → se lee con useParams() */}
        <Route path="/items/:id" element={<ItemDetailPage />} />
        {/* 404: SIEMPRE la última. "Temático" = con textos de 404.html */}
        <Route
          path="*"
          element={
            <section className="status">
              <h2>404 - Página no encontrada</h2>
              <Link to="/">Volver al inicio</Link>
            </section>
          }
        />
      </Routes>
    </Layout>
  );
}
```

> **OJO con los imports:** si el archivo dice `export function X` → `import { X } from ...` (con llaves). Si dice `export default` → `import X from ...` (sin llaves).

> **OJO:** fijate que el **nombre que importa App** sea igual al **nombre que exporta la página**. En los modelos Eventos y Gym, `EventoDetailPage.jsx` exportaba `GameDetailPage` → pantalla blanca.

---

## 4. Hook de la API — traer la lista

**De dónde sale:** el `fetch` del JS viejo del catálogo. Archivo en `hooks/` (ej. `useGames.js`, `useClases.js`). Si el que trae el esqueleto tiene nombres de OTRO parcial, creá uno nuevo con el nombre correcto.

```js
import { useEffect, useState } from "react";
import { apiFetch } from "../api/client.js";

export function useItems() {
  const [items, setItems] = useState([]);       // LISTA → []   (OBJETO → null)
  const [loading, setLoading] = useState(true); // arranca cargando
  const [error, setError] = useState(null);

  useEffect(() => {
    // useEffect no puede ser async → función async adentro y la llamo
    const cargar = async () => {
      try {
        const data = await apiFetch("/ENDPOINT");
        setItems(data);             // ← o data.algo (paso 0b)
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);          // pase lo que pase, deja de cargar
      }
    };

    cargar();
  }, []); // [] = una sola vez, al entrar

  return { items, loading, error };
}
```

**Si el README pide ordenar** (ej. "ordenado por fecha"):

```js
// [...data] = copia (no se modifica el original)
const ordenados = [...data].sort((a, b) => a.fecha.localeCompare(b.fecha)); // texto/fecha "2026-11-15"
// números: [...data].sort((a, b) => a.precio - b.precio)
// al revés: cambiás a por b
setItems(ordenados);
```

---

## 5. Tarjeta — una card

**De dónde sale:** la función del JS viejo que arma el HTML con backticks (`retornoCard`, `cardsHtml += ...`). Se **copia el HTML** y se traduce ([sección 13](#13-traductor-htmljs-viejo--jsx)).

```jsx
import { Link } from "react-router-dom";

// item llega como prop desde Home: <ItemCard item={item} />
export function ItemCard({ item }) {
  // Saco los campos que uso (nombres copiados del JSON)
  const { id, nombre, imagen, categoria, descripcion, extra } = item;

  return (
    <article className="card">
      {/* <a href="detalle.html?id=${id}"> → <Link to={`/items/${id}`}> */}
      <Link to={`/items/${id}`}>
        <img src={imagen} alt={nombre} />            {/* SIN comillas alrededor de { } */}
        <span className="badge">{categoria}</span>
        <h3 className="card-title">{nombre}</h3>
        <p>{descripcion}</p>

        {/* ${cond ? `...` : ''}  →  {cond && (...)} */}
        {extra && <p>{extra.nombre}</p>}
      </Link>
    </article>
  );
}
```

**Lo condicional, los casos de los modelos:**

```jsx
{/* Mostrar solo si existe y no está vacío (el "primer DLC") */}
{item.dlcs && item.dlcs.length > 0 && <p>🎁 {item.dlcs[0].nombre}</p>}

{/* Mostrar solo si se cumple algo (tickets < 500) */}
{item.tickets < 500 && <p>🔥 Solo {item.tickets} restantes</p>}

{/* Objeto adentro del objeto (la cerveza del Gym) */}
<p>{item.birra_incluida.nombre}</p>

{/* $ que se VE + variable */}
<span>${item.precio}</span>
```

> **CSS:** usá las clases que existen en `react/src/index.css` (Ctrl+F ahí). Si el CSS de React es copia de otro parcial, usá esas clases aunque los nombres no "peguen".

---

## 6. Home — la lista (3 casos)

Los 4 primeros bloques (`if`) son **siempre iguales**. Lo que cambia es el `return` final.

```jsx
import { useItems } from "../hooks/useItems.js";
import { ItemCard } from "../components/ItemCard.jsx";

export function HomePage() {
  const { items, loading, error } = useItems();

  // 1) Cargando (era el div "loading" del HTML)
  if (loading) {
    return <section className="status"><h2>⏳ Cargando...</h2></section>;
  }

  // 2) Error (ej. server apagado). Texto copiado del JS viejo
  if (error) {
    return (
      <section className="status">
        <h2>❌ Error al cargar</h2>
        <p>{error.message}</p>
      </section>
    );
  }

  // 3) Vacío
  if (items.length === 0) {
    return <section className="status"><h2>Sin resultados</h2></section>;
  }

  // 4) Datos → elegí el caso A, B o C
  return ( /* ... */ );
}
```

### Caso A: lista simple (sin agrupar)

```jsx
return (
  <section>
    <h1>Título copiado del index.html</h1>
    <div className="grid">
      {items.map((item) => (
        <ItemCard key={item.id} item={item} />
      ))}
    </div>
  </section>
);
```

### Caso B: agrupar vos con `filter` (la API da una lista y el JS viejo la separa por categoría)

```jsx
// Copiado del JS viejo (ej. const categorias = ['Cardio', 'Fuerza', ...].sort())
const CATEGORIAS = ["Cardio", "Fuerza", "Flexibilidad", "Combate"].sort();

return (
  <section>
    <h1>Catálogo</h1>
    {CATEGORIAS.map((cat) => {
      const deEstaCategoria = items.filter((item) => item.categoria === cat);
      if (deEstaCategoria.length === 0) return null; // sección vacía → no la muestro

      return (
        <section key={cat}>
          <h2>{cat}</h2>
          <div className="grid">
            {deEstaCategoria.map((item) => (
              <ItemCard key={item.id} item={item} />
            ))}
          </div>
        </section>
      );
    })}
  </section>
);
```

### Caso C: la API ya viene agrupada (objeto)

Ej. `{ "PC": [...], "PlayStation": [...] }`. El estado del hook arranca en `null`, y el `if` de vacío es `if (!items)`.

```jsx
const GRUPOS = ["PC", "PlayStation", "Xbox", "Nintendo"];

return (
  <section>
    {GRUPOS.map((grupo) => {
      const lista = items[grupo];                    // la lista de ESE grupo
      if (!lista || lista.length === 0) return null;

      return (
        <section key={grupo}>
          <h2>🎮 {grupo}</h2>
          <div className="grid">
            {lista.map((item) => (
              <ItemCard key={item.id} item={item} grupo={grupo} />
            ))}
          </div>
        </section>
      );
    })}
  </section>
);
```

> Si no sabés los nombres de los grupos: `Object.entries(items).map(([grupo, lista]) => ...)`.
> Si querés todo junto en una lista: `Object.values(data).flat()`.

### Extra: filtro o buscador en el Home

```jsx
const [busqueda, setBusqueda] = useState("");           // lo que ESCRIBE → useState
const filtrados = items.filter((item) =>
  item.nombre.toLowerCase().includes(busqueda.toLowerCase())
);
// ...
<input value={busqueda} onChange={(e) => setBusqueda(e.target.value)} placeholder="Buscar..." />
{filtrados.map((item) => <ItemCard key={item.id} item={item} />)}   // ← map sobre FILTRADOS
```

---

## 7. Detalle — un item por id

**De dónde sale:** el JS viejo del detalle. Antes: `new URLSearchParams(location.search).get('id')`. Ahora: `useParams()`.

```jsx
import { useParams, Link } from "react-router-dom";
import { useState, useEffect } from "react";
import { apiFetch } from "../api/client.js";

export function ItemDetailPage() {
  const { id } = useParams();               // el :id de la ruta
  const [item, setItem] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const cargar = async () => {
      setLoading(true);
      setError(null);
      try {
        const data = await apiFetch(`/ENDPOINT/${id}`);
        setItem(data);                      // ← o data.algo
      } catch (err) {
        // 404 = no existe → no es "error", es "no encontrado"
        if (err.message === "Error 404") {
          setItem(null);
        } else {
          setError(err);
        }
      } finally {
        setLoading(false);
      }
    };

    cargar();
  }, [id]); // [id] = si cambia el id, vuelve a buscar

  if (loading) return <section className="status"><h2>⏳ Cargando...</h2></section>;

  if (error) {
    return (
      <section className="status">
        <h2>❌ Error al cargar</h2>
        <p>{error.message}</p>
        <Link to="/">Volver</Link>
      </section>
    );
  }

  if (!item) {
    return (
      <section className="status">
        <h2>❌ No encontrado</h2>
        <Link to="/">Volver</Link>
      </section>
    );
  }

  return (
    <section>
      <h1>{item.nombre}</h1>
      <img src={item.imagen} alt={item.nombre} />
      <p>{item.descripcion}</p>

      {/* Objeto adentro: item.algo.campo */}
      <p><strong>Procesador:</strong> {item.requisitos.procesador}</p>

      {/* Lista de textos (horarios, modos, invitados...) */}
      <ul>
        {item.horarios.map((h) => <li key={h}>{h}</li>)}
      </ul>

      {/* Lista que puede venir vacía → ternario */}
      {item.invitados.length > 0 ? (
        <ul>{item.invitados.map((i) => <li key={i}>{i}</li>)}</ul>
      ) : (
        <p>Sin invitados confirmados</p>
      )}

      {/* Lista de objetos (DLCs) */}
      {item.dlcs.map((dlc) => (
        <div key={dlc.nombre}>
          <p>{dlc.nombre} - {dlc.precio}</p>
        </div>
      ))}

      <Link to="/">Volver</Link>
    </section>
  );
}
```

> **Atajo** para no escribir `item.birra_incluida.x` mil veces: `const birra = item.birra_incluida;` antes del `return`.

> **Si el detalle no trae un dato** que hay que mostrar (ej. la plataforma en GameHub): pedí también la lista y buscalo:
> ```js
> const todos = await apiFetch("/videojuegos");
> for (const [plat, juegos] of Object.entries(todos)) {
>   if (juegos.some((j) => j.id === juego.id)) { setPlatform(plat); break; }
> }
> ```

---

## 8. Contexto de LOGIN (AuthContext)

**De dónde sale:** `js/login.js` o `js/auth.js`. **Las keys de localStorage se copian EXACTAS** de ahí (buscá `localStorage.setItem`).

```jsx
import { createContext, useState, useEffect } from "react";

export const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null); // null = nadie logueado

  // Al arrancar: si había sesión guardada, la recupero (por eso sobrevive al F5)
  useEffect(() => {
    const usuario = localStorage.getItem("usuario");
    const rol = localStorage.getItem("rol");
    if (usuario) {
      setUser({ fullName: usuario, rol });
    }
  }, []);

  const login = (userData) => {
    setUser(userData);
    localStorage.setItem("usuario", userData.fullName);
    localStorage.setItem("rol", userData.rol);
  };

  const logout = () => {
    setUser(null);
    localStorage.removeItem("usuario");
    localStorage.removeItem("rol");
  };

  // Estos nombres son los que usás con: const { user, login, logout } = useAuth();
  const value = { user, login, logout };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}
```

**Variante: el JS viejo guarda el usuario ENTERO como JSON** (ej. `localStorage.setItem('user', JSON.stringify(adminData))` + `isLoggedIn`):

```jsx
useEffect(() => {
  const logueado = localStorage.getItem("isLoggedIn") === "true";
  const guardado = JSON.parse(localStorage.getItem("user")); // texto → objeto
  if (logueado && guardado) setUser(guardado);
}, []);

const login = (userData) => {
  setUser(userData);
  localStorage.setItem("user", JSON.stringify(userData)); // objeto → texto
  localStorage.setItem("isLoggedIn", "true");
};

const logout = () => {
  setUser(null);
  localStorage.removeItem("user");
  localStorage.removeItem("isLoggedIn");
};
```

> localStorage guarda **solo texto**. Objeto sin `JSON.stringify` = queda `"[object Object]"`.

**El hook `useAuth.js`** casi siempre ya viene hecho. Si no:

```js
import { useContext } from "react";
import { AuthContext } from "../context/AuthContext.jsx";

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth debe usarse dentro de un <AuthProvider>");
  return ctx;
}
```

---

## 9. LoginForm

**De dónde sale:** `validarUsuario` / `login` del JS viejo (el `fetch` con `method: 'POST'`). El mensaje de error se copia del `alert` viejo.

```jsx
import { useState } from "react";
import { useAuth } from "../hooks/useAuth.js";
import { apiFetch } from "../api/client.js";

export function LoginForm() {
  const { login } = useAuth();
  const [username, setUsername] = useState("");   // lo que ESCRIBE → useState
  const [password, setPassword] = useState("");
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (event) => {
    event.preventDefault();       // que NO recargue la página
    setError(null);
    setLoading(true);

    try {
      const usuario = await apiFetch("/login", {
        method: "POST",
        body: JSON.stringify({ username, password }),
      });

      // Llegó acá = credenciales OK (si no, apiFetch tiró error 401)
      // Lo que guardes acá depende de cómo lo guardaba el JS viejo:
      login({ fullName: `${usuario.firstName} ${usuario.lastName}`, rol: usuario.rol });
      // variante "usuario entero": login(usuario);
    } catch (err) {
      setError("❌ Usuario o contraseña incorrectos");   // texto del alert viejo
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" placeholder="Usuario" value={username}
        onChange={(e) => setUsername(e.target.value)} required />
      <input type="password" placeholder="Contraseña" value={password}
        onChange={(e) => setPassword(e.target.value)} required />
      <button type="submit" disabled={loading}>
        {loading ? "Ingresando..." : "Ingresar"}
      </button>
      {error && <p style={{ color: "#ffb3b3" }}>{error}</p>}
    </form>
  );
}
```

> Si el esqueleto ya trae el form con `setError(...)` y muestra `{error.message}`, entonces poné `setError(new Error("❌ ..."))`.
> **Usuarios para probar:** `data/usuarios.json` (o `administradores.json`).

---

## 10. Layout — header con login/usuario

**De dónde sale:** el `<header>` y `<footer>` de `index.html` (textos y logo) + `mostrarUsuario` del JS viejo.

```jsx
import { Link, useNavigate } from "react-router-dom";
import { useAuth } from "../hooks/useAuth.js";
import { LoginForm } from "./LoginForm.jsx";

export function Layout({ children }) {
  const { user, logout } = useAuth();      // hook del CONTEXTO (no el de la API)
  const navigate = useNavigate();
  const currentYear = new Date().getFullYear();

  const handleLogout = () => {
    logout();
    navigate("/");
  };

  return (
    <div className="app-shell">
      <header>
        <span className="brand-title">LOGO / NOMBRE copiado del index.html</span>
        <nav>
          <Link to="/">Inicio</Link>

          {/* SI hay user → nombre + botón; SI NO → formulario */}
          {user ? (
            <>
              <span>Bienvenido, {user.fullName} - {user.rol}</span>
              <button onClick={handleLogout}>Cerrar sesión</button>
            </>
          ) : (
            <LoginForm />
          )}
        </nav>
      </header>

      {/* children = la página que toca según la ruta */}
      <main>{children}</main>

      <footer>
        <p>© {currentYear} Texto copiado del footer</p>
      </footer>
    </div>
  );
}
```

> **OJO** con `user.fullName` vs `user.firstName`: usá lo que **guardaste** en `login(...)`. Si guardaste el usuario entero, es `user.firstName`.

**Links con "activo" (menú):** `NavLink` le pone la clase `active` solo:

```jsx
<NavLink to="/" end className="nav-link">Inicio</NavLink>      {/* "end" solo en "/" */}
<NavLink to="/recientes" className="nav-link">Recientes</NavLink>
```

**Contador en el menú (badge)** si hay lista guardada:

```jsx
const { lista } = useLista();
<span className="badge">{lista.length}</span>                                    // cuántos hay
<span className="badge">{lista.reduce((acc, it) => acc + it.cantidad, 0)}</span> // suma de unidades
```

---

## 11. Contexto de LISTA GUARDADA (historial, favoritos, carrito)

Para cuando el README dice "guardar las últimas consultas", "favoritos", "carrito", "sin duplicados", "persistir en localStorage". **De dónde sale:** las funciones del JS viejo que hacen `localStorage.getItem/setItem` (ej. `guardarEnHistorial`, `limpiarHistorial`).

```jsx
import { createContext, useState, useEffect } from "react";

export const ListaContext = createContext();

const KEY = "historialConsultas"; // ← la key EXACTA del JS viejo

// Leer lo guardado. Si no hay o está roto → []
function leerLista() {
  try {
    const data = JSON.parse(localStorage.getItem(KEY));
    return Array.isArray(data) ? data : [];
  } catch {
    return [];
  }
}

export function ListaProvider({ children }) {
  // leerLista SIN paréntesis → React la llama una sola vez al arrancar
  const [lista, setLista] = useState(leerLista);

  // Cada vez que cambia → la guardo
  useEffect(() => {
    localStorage.setItem(KEY, JSON.stringify(lista));
  }, [lista]);

  // AGREGAR sin duplicados
  // (prev) => ...  evita duplicados cuando React corre el efecto 2 veces (StrictMode)
  const agregar = (nuevo) => {
    setLista((prev) => {
      if (prev.some((x) => x.id === nuevo.id)) return prev;   // ya está → no cambio nada
      return [...prev, nuevo];                                // copia + el nuevo (NUNCA push)
    });
  };

  // QUITAR uno
  const quitar = (id) => {
    setLista((prev) => prev.filter((x) => x.id !== id));
  };

  // VACIAR
  const limpiar = () => setLista([]);

  return (
    <ListaContext.Provider value={{ lista, agregar, quitar, limpiar }}>
      {children}
    </ListaContext.Provider>
  );
}
```

**Su hook** (igual que `useAuth`, cambian los nombres):

```js
import { useContext } from "react";
import { ListaContext } from "../context/ListaContext.jsx";

export function useLista() {
  const ctx = useContext(ListaContext);
  if (!ctx) throw new Error("useLista debe usarse dentro de ListaProvider");
  return ctx;
}
```

**Usarlo:**

```jsx
// En el detalle, cuando llegan los datos (historial tipo Clima):
agregar({ id: data.id, ciudad: data.nombre, fecha: new Date().toLocaleString() });

// En una página que muestra lo guardado:
const { lista, quitar, limpiar } = useLista();

{lista.length === 0 ? (
  <p>No hay nada guardado.</p>
) : (
  <ul>
    {lista.map((x) => (
      <li key={x.id}>
        <Link to={`/items/${x.id}`}>{x.ciudad} - {x.fecha}</Link>
        <button onClick={() => quitar(x.id)}>🗑️</button>   {/* flecha para pasar el id */}
      </li>
    ))}
  </ul>
)}

<button onClick={() => { if (confirm("¿Vaciar?")) limpiar(); }}>Limpiar</button>
```

**Si el README dice...**

| Frase | Código |
|---|---|
| "máximo X" (cada cosa cuenta 1) | en `agregar`: `if (prev.length >= MAX) { alert("..."); return prev; }` |
| "sin duplicados" | `if (prev.some((x) => x.id === nuevo.id)) return prev;` |
| "si ya está, sumar cantidad" | `prev.map((x) => x.id === nuevo.id ? { ...x, cantidad: x.cantidad + 1 } : x)` |
| "total / suma" | `lista.reduce((acc, x) => acc + x.precio * x.cantidad, 0)` |
| "vaciar con confirmación" | `if (confirm("texto exacto")) limpiar();` |

---

## 12. Formulario con `<select>` / buscador

Cuando el Home no es un catálogo sino un "elegí una opción y consultá" (modelo Clima). **De dónde sale:** el JS viejo que llena el `<select>` con `createElement("option")` y el submit que hace `window.location.href = ...`.

```jsx
import { useState, useEffect } from "react";
import { useNavigate } from "react-router-dom";

function Home() {
  const navigate = useNavigate();
  const [opciones, setOpciones] = useState([]);
  const [seleccion, setSeleccion] = useState("");   // lo que ELIGE → useState
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    getItems()                                       // de services/api.js
      .then((lista) => {
        setOpciones(lista);
        if (lista.length > 0) setSeleccion(String(lista[0].id)); // primera por defecto
      })
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  const handleSubmit = (e) => {
    e.preventDefault();
    navigate(`/clima/${seleccion}`);   // antes: window.location.href = "clima.html?id=..."
  };

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>⚠️ {error}</p>;

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="opciones">Seleccione:</label>
      {/* select CONTROLADO: value + onChange */}
      <select id="opciones" value={seleccion} onChange={(e) => setSeleccion(e.target.value)}>
        {opciones.map((o) => (
          // si el JSON tiene ids repetidos: key={`${o.id}-${o.nombre}`}
          <option key={o.id} value={o.id}>{o.nombre}</option>
        ))}
      </select>
      <button type="submit">Consultar</button>
    </form>
  );
}
```

> **Datos rotos en el JSON** (ids repetidos, nombres repetidos): no los arregles en el JSON (no se toca). Usá una `key` combinada y **mencionalo en la defensa**.

---

## 13. Traductor HTML/JS viejo → JSX

| ❌ Viejo | ✅ React | Por qué |
|---|---|---|
| `class="card"` | `className="card"` | En JSX es className |
| `for="input"` | `htmlFor="input"` | En JSX es htmlFor |
| `${item.nombre}` | `{item.nombre}` | Llaves, sin `$` |
| `src="${item.img}"` | `src={item.img}` | Variable sola: llaves **SIN comillas** |
| `class="badge-${tipo}"` | ``className={`badge-${tipo}`}`` | Texto + variable: backticks adentro de llaves |
| `style="display:none"` | se borra | Se muestra con `if` / `&&` / ternario |
| `style="margin-top: 2rem"` | `style={{ marginTop: "2rem" }}` | Objeto, camelCase |
| `id="algo"` (para getElementById) | se borra | En React no se usa getElementById |
| `<a href="detalle.html?id=${id}">` | ``<Link to={`/items/${id}`}>`` | No hay `.html` |
| `<a href="index.html">` | `<Link to="/">` | |
| `onclick="..."` / `addEventListener('click')` | `onClick={() => ...}` | Función |
| `addEventListener('submit')` | `<form onSubmit={handleSubmit}>` + `e.preventDefault()` | |
| `.map(x => `<li>${x}</li>`).join('')` | `.map((x) => <li key={x}>{x}</li>)` | Con `key`, sin join |
| `forEach` + `innerHTML +=` | `.map(...)` en el return | |
| `${cond ? `<p>..</p>` : ''}` | `{cond && <p>..</p>}` | |
| `${cond ? `A` : `B`}` | `{cond ? <A/> : <B/>}` | |
| `lista.push(x)` | `setLista([...lista, x])` | No se modifica, se copia |
| `value="1"` en input | `value={cantidad}` + `onChange` | Input controlado |
| `window.location.href = "x.html"` | `navigate("/x")` | `useNavigate()` |
| `new URLSearchParams(location.search).get("id")` | `const { id } = useParams()` | |
| `<img>` / `<input>` / `<br>` | `<img />` / `<input />` / `<br />` | Se cierran con `/>` |
| `<table><tr>` | `<table><tbody><tr>` | React se queja sin tbody |

**¿Cuál uso?**

| Quiero... | Uso | Devuelve |
|---|---|---|
| Cuántos hay | `lista.length` | número |
| Sumar algo de cada uno | `lista.reduce((acc, x) => acc + x.campo, 0)` | número |
| Saber SI hay alguno | `lista.some((x) => x.id === id)` | true/false |
| Traer UNO | `lista.find((x) => x.id === id)` | el elemento o undefined |
| Quedarme con algunos / sacar uno | `lista.filter((x) => x.id !== id)` | lista nueva |
| Dibujar cada uno | `lista.map((x) => <Card key={x.id} ... />)` | JSX |
| Ordenar | `[...lista].sort((a, b) => a.x - b.x)` | lista nueva |

> **OJO con los ids:** lo que viene de `useParams()` es **texto** (`"5"`), el del JSON es **número** (`5`). Para comparar: `x.id === Number(id)`.

---

## 14. Cómo leer un error

1. **F12** → pestaña **Console**. Leé **solo la primera línea roja**.
2. Mirá qué archivo dice a la derecha (o en los `at ...`).

| La primera línea dice... | Significa | Mirá |
|---|---|---|
| `... only in the context of a <Router>` | Falta `BrowserRouter` (o hay dos `<App />`) | `main.jsx` |
| `debe usarse dentro de un <...Provider>` | Falta el Provider | `main.jsx` |
| `Cannot read properties of undefined (reading 'map' / 'length' / 'nombre')` | La variable no existe o vino con otro nombre | El `{ }` del hook / `setX(data...)` / el campo del JSON |
| `Cannot read properties of null` | Usás `item.x` antes de que llegue | Falta el `if (!item) return ...` |
| `x.map is not a function` | Guardaste un objeto, no una lista | `setX(data)` → `setX(data.algo)` |
| `does not provide an export named X` | Import con/sin llaves mal, o nombre distinto | El `import` y el `export` |
| `X is not defined` | No lo importaste | Los imports de arriba |
| `Failed to fetch` | El server está apagado (o URL mal) | Terminal 1: `npm start` |
| `Each child in a list should have a unique "key"` | Falta `key` en un `.map` (o hay repetidas) | El `.map` |
| `Objects are not valid as a React child` | Pusiste un objeto entero en `{ }` | `{item.algo}` → `{item.algo.nombre}` |
| Página en blanco sin error | Archivo sin guardar | Ctrl+K S (guardar todo) |
| `Download the React DevTools` | **NO es un error**. Ignoralo | — |

---

## 15. Trampas que ya vi en los modelos

| Trampa | Qué hacer |
|---|---|
| El esqueleto está **copiado de otro parcial** (dice GAMEHUB, `useGames`, `GameCard`, "videojuegos" en un parcial de gimnasio) | Cambiar textos y nombres. Crear `useClases`, `ClaseCard`... |
| La página exporta un nombre distinto al que importa `App.jsx` | Igualar los nombres |
| `main.jsx` sin `BrowserRouter` ni Provider | Agregarlos ([sección 2](#2-mainjsx--envolver-la-app)) |
| `loading` arranca en `false` | Ponerlo en `true` (si no, un instante muestra "Sin datos") |
| El esqueleto trae una lista de grupos que no coincide con los datos | Mirar el JSON real. Si el JS viejo no agrupa, **no agrupes** |
| La lista viene adentro de un objeto (`{ ciudades: [...] }`) | `data.ciudades` |
| Las keys de localStorage son otras (`user` + `isLoggedIn` en vez de `usuario` + `rol`) | Copiarlas del JS viejo |
| `user.fullName` vs `user.firstName` | Usar lo que guardaste en `login` |
| JSON con ids repetidos | `key` combinada; no tocar el JSON; mencionarlo |
| El JS viejo usa rutas relativas (`/api/...`) | En React, siempre `http://localhost:3000/api` |
| Copilot / la IA sugiere nombres de otro parcial | Leé cada sugerencia antes de aceptarla |

---

## 16. Preguntas típicas de defensa

**¿Qué es una SPA?** Una sola página HTML. React cambia lo que se ve según la URL sin recargar (React Router).

**¿Para qué sirve React Router?** Para mostrar un componente según la URL. `<Routes>` + `<Route path element>`. `Link` navega sin recargar. `useParams` lee el `:id`. `useNavigate` navega desde código. `path="*"` atrapa todo lo que no existe (404).

**¿Diferencia entre `<a href>` y `<Link to>`?** `<a>` recarga toda la página y pierde el estado. `Link` solo cambia la vista.

**¿Qué es `useState`?** Una variable de estado: cuando la cambiás con `setX`, React vuelve a dibujar el componente. No se modifica directo (`x = 5` no funciona; `push` tampoco).

**¿Qué es `useEffect`?** Código que corre después de dibujar. Con `[]` corre una sola vez (al entrar): ahí va el fetch. Con `[id]` corre cada vez que cambia el id. Sin array, corre en cada render (casi nunca se quiere).

**¿Por qué no hacés `useEffect(async () => ...)`?** Porque `useEffect` no puede devolver una promesa. Por eso se crea una función `async` adentro y se la llama.

**¿Qué es el Context?** Un estado global: lo que pongo en `value` lo puede leer cualquier componente con `useContext`, sin pasar props de padre a hijo a nieto (eso es "prop drilling").

**¿Qué es un custom hook?** Una función que empieza con `use` y usa otros hooks adentro. Sirve para reutilizar lógica (`useAuth` = atajo a `useContext(AuthContext)`; `useItems` = fetch + loading + error).

**¿Por qué el `if (!ctx) throw new Error` en `useAuth`?** Para que si alguien usa el hook fuera del Provider, el error diga exactamente qué falta.

**¿Cómo persiste la sesión al recargar?** En `login` guardo en `localStorage`; al arrancar, un `useEffect` lo lee y hace `setUser`. En `logout` lo borro de los dos lados.

**¿Por qué `JSON.stringify` / `JSON.parse`?** localStorage solo guarda texto. Objeto → texto para guardar; texto → objeto para leer.

**¿Qué son las props?** Los datos que un componente padre le pasa a un hijo: `<ItemCard item={item} />` → `function ItemCard({ item })`.

**¿Para qué sirve `key` en el `.map`?** Para que React identifique cada elemento y actualice solo el que cambió. Tiene que ser único (el `id`), no el índice si la lista cambia.

**¿Qué es un componente controlado?** Un input cuyo valor lo maneja React: `value={estado}` + `onChange={(e) => setEstado(e.target.value)}`.

**¿Por qué `e.preventDefault()` en el submit?** Porque el form por defecto recarga la página y se pierde todo el estado.

**¿Por qué `(prev) => ...` en el `setLista`?** Para usar el valor más actual del estado. Si llamo dos veces seguidas con la variable vieja, la segunda pisa a la primera (o duplica).

**¿Cómo manejás loading / error / vacío?** Tres estados con `useState`; en la página, `if (loading) return ...`, `if (error) return ...`, `if (lista.length === 0) return ...`, y recién al final los datos.

**¿Qué hace `apiFetch`?** Centraliza el fetch: arma la URL con la base, chequea `response.ok` (fetch no falla solo con un 404) y devuelve el JSON. Así no repito eso en cada archivo.

**¿Por qué 2 servidores?** Uno es la API (Express, puerto 3000, da los datos). El otro es Vite (5173, sirve la app React). Express tiene `cors()` para que React (otro puerto) le pueda pedir datos.

---

## 17. Checklist antes de entregar

- [ ] Todo guardado (sin puntito blanco en las pestañas): **Ctrl+K S**.
- [ ] Sin `class=`, sin `for=`, sin `style="..."` en texto, sin `.html` en los links.
- [ ] Sin `getElementById`, sin `innerHTML`, sin `document.` (la rúbrica lo castiga).
- [ ] Sin textos, nombres ni emojis de otro parcial (buscá con Ctrl+Shift+F: `GameHub`, `videojuego`, `TODO`, `console.warn`).
- [ ] La lista carga. Apago el server → sale el error (no pantalla blanca).
- [ ] Click en una tarjeta → detalle. Id inventado en la URL → "no encontrado".
- [ ] URL inventada (`/asdasd`) → 404 con link para volver.
- [ ] Login correcto → aparece el usuario. Login mal → mensaje de error.
- [ ] **F5** → sigo logueado / la lista guardada sigue ahí.
- [ ] Cerrar sesión → vuelve el formulario; F5 y sigue deslogueado.
- [ ] Sin duplicados en la lista guardada (si lo pide).
- [ ] Consola (F12) sin errores rojos.
- [ ] `git add .` → `git commit -m "feat: migración a React"` → `git push` (si lo piden).
