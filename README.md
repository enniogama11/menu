# Eureka Lounge - Menu Digital

Menu digital minimalista com design premium, refatorado do zero com **Firebase integrado**.

## 🎯 Características

✅ **Design preservado** - Layout elegante com tema dourado/preto  
✅ **Firestore** - Armazena pedidos na nuvem (autenticação anônima)  
✅ **Carrinho local** - LocalStorage para persistência  
✅ **Busca em tempo real** - Filtra pratos/bebidas  
✅ **PDF & WhatsApp** - Envio de pedidos  
✅ **Responsivo** - Mobile-first  

## 📂 Estrutura

```
├── index.html              # Página principal
├── css/style.css           # Estilos (design preservado)
├── data/menu.json          # Menu (categorias e produtos)
├── img/                    # Logo e imagens
└── js/
    ├── firebase.js         # Configuração do Firebase + Firestore
    └── main.js             # Lógica do app (menu, carrinho, pedidos)
```

## 🚀 Quick Start

### 1. Testar localmente

```bash
cd c:\Users\eniog\Downloads\eureka-main
python -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.

### 2. Firebase Setup (Opcional)

O app já está configurado com a conta Firebase `menu-digital-4e85b`. Pedidos são salvos automaticamente em:

```
Firestore → Collection "orders"
```

Para visualizar os pedidos:
1. Abra [Firebase Console](https://console.firebase.google.com)
2. Acesse o projeto `menu-digital-4e85b`
3. Vá para **Firestore Database** → Collection **orders**

### 3. Deploy

Coloque os arquivos em um servidor web (Apache, Nginx, Vercel, Netlify, etc).

---

## 🔧 Configuração Firebase

Se precisar alterar a configuração, edite `js/firebase.js`:

```javascript
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  // ... outras propriedades
};
```

## 📝 Funcionalidades

- **Renderização dinâmica** do menu a partir de `data/menu.json`
- **Busca** filtra por nome e descrição
- **Filtro por categoria** com botões navegáveis
- **Carrinho** armazena no localStorage
- **PDF** baixa recibo com html2pdf
- **WhatsApp** compartilha pedido via link
- **Firestore** salva cada pedido com timestamp e ID do usuário

## 🎨 Customização

### Mudar menu
Edite `data/menu.json` com suas categorias e produtos.

### Mudar cores
Em `css/style.css`, altere as variáveis CSS:
```css
:root {
    --gold: #d4af37;
    --bg: #000000;
    /* ... */
}
```

### Mudar número WhatsApp
Em `js/main.js`, atualize:
```javascript
window.open(`https://wa.me/244950671427?text=...`)
```

---

## 📦 Dependências

- **Firebase** (versão 9.22.1) - CDN
- **QRCode.js** - CDN
- **html2pdf** - CDN
- **Phosphor Icons** - CDN

Tudo é carregado via **ES Modules** (sem build necessário).

---

## ⚙️ Tecnologias

- HTML5 / CSS3
- JavaScript (ES6+ Modules)
- Firebase (Auth + Firestore)
- LocalStorage

**Sem frameworks!** Código vanilla puro e otimizado.

---

## 📄 Licença

Eureka Lounge © 2026
