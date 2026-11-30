<div align="center">

<img src="build/icon.png" width="88" alt="POS Comidas" />

# POS Comidas

**Sistema de punto de venta de escritorio para festivales y eventos de comida.**
Funciona **100% offline**, imprime tickets y comandas, y se actualiza solo.

[![Descargar](https://img.shields.io/github/v/release/Felipe2194/pos-comidas-releases?label=descargar&style=for-the-badge&logo=windows&color=f97316)](https://github.com/Felipe2194/pos-comidas-releases/releases/latest)

![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Offline first](https://img.shields.io/badge/offline-first-22c55e?style=flat-square)

</div>

---

## ✨ Por qué es interesante

- **Software en producción**: se usa en eventos reales, en PCs sin internet garantizado.
- **Offline-first**: toda la operación vive en una base **SQLite local** (`better-sqlite3`), con copias de seguridad automáticas diarias.
- **Integración con hardware**: imprime el **ticket del cliente** y la **comanda de cocina** en ticketeras térmicas de 58/80 mm.
- **Distribución profesional**: instalador NSIS para Windows y **actualizaciones automáticas** publicadas en GitHub Releases con `electron-updater`, con backup de la base antes de cada actualización.
- **Operación pensada para el mostrador**: todo se maneja con atajos de teclado (F1–F9).

## 🧾 Funciones

- **Vender (F1)**: grilla de productos por categoría, buscador (F8), notas por ítem para cocina ("sin sal"), observaciones, tipo de pedido (mostrador / para llevar / delivery / mesa), descuento, ítem libre. Cobrar con F9.
- **Cobro**: efectivo (con cálculo de vuelto), transferencia, Mercado Pago QR, débito, crédito, o **pago mixto** dividido entre varios medios. Los medios se configuran.
- **Impresión en ticketera**: al confirmar la venta se imprime automáticamente el **ticket del cliente** y la **comanda de cocina** (letra grande, sin precios, con notas). Papel de 58 u 80 mm. Sin impresora configurada muestra vista previa.
- **Caja (F2)**: apertura con fondo inicial, ingresos/egresos de efectivo, cierre con arqueo (esperado vs. contado → faltante/sobrante), impresión del cierre, historial de cajas.
- **Verificar pagos (F3)**: lista de transferencias/QR/tarjetas pendientes. Se marca cada una como "Llegó" o "No llegó" (con motivo). Un contador en el menú muestra cuántas quedan pendientes.
- **Ventas (F4)**: historial por fecha, detalle, reimpresión, anulación (con motivo y PIN), más vendidos, exportación a Excel.
- **Productos (F5)** y **Configuración (F6)**: precios, categorías, ocultar productos sin stock, datos del ticket, impresora, PIN de administrador, copias de seguridad.

## 🏗️ Arquitectura

```mermaid
flowchart LR
    subgraph Renderer["🖥️ Renderer · React + Vite"]
        P[Páginas<br/>Vender · Caja · Pagos · Ventas · Productos · Config]
    end
    subgraph Main["⚙️ Proceso principal · Electron"]
        PRE[preload.js<br/>API segura vía contextBridge]
        DB[db.js<br/>better-sqlite3]
        PR[print.js<br/>ticket + comanda]
        XL[excel.js<br/>exportación]
        UP[updater.js<br/>electron-updater]
    end
    P -- IPC --> PRE
    PRE --> DB
    PRE --> PR
    PRE --> XL
    PRE --> UP
    DB --> SQL[(pos.sqlite<br/>%APPDATA%)]
    DB --> BK[(Backups diarios<br/>últimas 30)]
    PR --> T[🖨️ Ticketera térmica<br/>58 / 80 mm]
    UP <--> GH[GitHub Releases<br/>pos-comidas-releases]
```

### Modelo de datos

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : agrupa
    CASH_SESSIONS ||--o{ CASH_MOVEMENTS : registra
    CASH_SESSIONS ||--o{ SALES : contiene
    SALES ||--|{ SALE_ITEMS : tiene
    SALES ||--|{ SALE_PAYMENTS : "se paga con"
    PRODUCTS ||--o{ SALE_ITEMS : "se vende en"
    CASH_SESSIONS {
        int id PK
        real opening_amount
        real expected_cash
        real counted_cash
        real difference
        text status
    }
    SALES {
        int id PK
        int number
        int session_id FK
        real total
        text order_type
        text status
    }
    SALE_PAYMENTS {
        int id PK
        int sale_id FK
        text method
        real amount
        text verify_status
    }
```

### Flujo de una venta

```mermaid
sequenceDiagram
    actor C as Cajero
    participant UI as Vender (F1)
    participant DB as SQLite
    participant T as Ticketera
    C->>UI: agrega productos y notas para cocina
    C->>UI: F9 · cobra (efectivo / QR / mixto)
    UI->>DB: guarda venta + ítems + pagos (transacción)
    UI->>T: ticket del cliente
    UI->>T: comanda de cocina (sin precios)
    Note over DB: transferencias y QR quedan<br/>"pendientes de verificar" (F3)
```

## 🚀 Desarrollo

```bash
npm install
npm run dev      # Vite + Electron con recarga en caliente
npm start        # build + abrir la app
npm run dist     # genera el instalador .exe en /release
```

Requiere Node 22+. `better-sqlite3` usa un binario precompilado para Electron (no hace falta Visual Studio).

## 📦 Publicar una versión (actualización automática)

Los instaladores se publican en el repo `Felipe2194/pos-comidas-releases` (solo el `.exe` y `latest.yml`).

1. Subir `"version"` en `package.json` (ej. `1.3.0` → `1.3.1`) y commitear.
2. `npm run release` (usa la sesión de `gh`; arma el instalador, lo sube como Release y crea el tag).
3. `git push && git push --tags`.

Las PCs de los clientes, cuando tienen internet, buscan versiones al arrancar y cada 4 horas, la descargan en segundo plano
y **preguntan** antes de instalar ("Actualizar ahora" / "Más tarde"). Si eligen más tarde, queda un aviso en el menú.
Antes de instalar se guarda una copia `pos-<fecha>-antes-de-actualizar-v<versión>.sqlite` en la carpeta de backups.
Los datos (`%APPDATA%`) no se tocan al actualizar.

> Las PCs con versiones anteriores a la 1.3.0 no tienen el actualizador: hay que instalarles la 1.3.0 a mano una sola vez.

## 💾 Datos

- Base de datos: `%APPDATA%\pos-comidas\data\pos.sqlite`
- Copia automática diaria (últimas 30): `%APPDATA%\pos-comidas\backups\`
- Las ventas no se borran: se anulan, y sólo dentro de la caja abierta.

## 🖨️ Ticketera

Instalar el driver de Windows de la ticketera (Epson TM-T20, Xprinter, 3nStar, Gadnic, etc.), elegirla en Configuración → Ticketera y usar "Imprimir prueba". Si la ticketera corta el papel, el corte lo maneja el driver.

---

<div align="center">
Hecho por <a href="https://github.com/Felipe2194">Felipe Giovanardi</a> · <a href="https://www.linkedin.com/in/felipe-giovanardi/">LinkedIn</a> · <a href="https://portfolio-theta-sandy-58.vercel.app/">Portfolio</a>
</div>
