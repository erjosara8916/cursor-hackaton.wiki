Bot de Telegram: El Consolidador de Noticias 🇸🇻
El Problema: Quieres estar al día con las noticias de El Salvador, pero no tienes tiempo de revisar La Prensa Gráfica, El Diario de Hoy, El Faro, etc.

La Solución: Un bot que, con un solo comando /noticias, hace scraping de las portadas de los 3 principales periódicos del país, toma los titulares, se los pasa a un LLM y te entrega un resumen ejecutivo del panorama nacional en 150 palabras.

El Componente de IA: Resumen de múltiples fuentes. El prompt sería: "Basado en estos titulares y entradillas de diferentes periódicos, genera un único párrafo que resuma el estado actual de las noticias en El Salvador."

Factibilidad en 2 horas (Media-Alta): Similar a la idea del hilo de Twitter. El reto es el scraping de 3 sitios distintos. Pero el valor es enorme: un briefing diario personalizado y súper rápido.

¡Excelente elección! La idea 5, "El Consolidador de Noticias", tiene un gran impacto y es un proyecto perfecto para demostrar varias habilidades en poco tiempo.

Aquí tienes el plan de batalla detallado, de cero a héroe, para construir este bot en 2 horas usando tu stack y Cursor.

El Plan de Batalla: Consolidador de Noticias 🇸🇻
Objetivo: Un bot de Telegram que al recibir el comando /noticias responde con un resumen de los titulares de los principales periódicos de El Salvador.

Stack Tecnológico Recomendado:

Lenguaje: Node.js

Servidor: Express.js (Súper ligero, ideal para manejar el bot)

Librería de Bot: node-telegram-bot-api

Web Scraping: axios (para obtener el HTML) + cheerio (para parsearlo)

Inteligencia Artificial: Google Gemini API (usando el paquete @google/generative-ai)

Entorno: nodemon para desarrollo, dotenv para las claves de API.

Paso a Paso (Cronometrado para 2 Horas)
Fase 1: Preparación y "Hola Mundo" (Primeros 20 minutos)
Crear el Bot en Telegram:

Abre Telegram y busca al bot llamado BotFather.

Envíale el comando /newbot.

Sigue sus instrucciones: dale un nombre (ej. "Noticias SV Consolidador") y un username (ej. "NoticiasSVBot").

¡Guarda el token HTTP API que te da! Es la llave para controlar tu bot.

Inicializar el Proyecto Node.js:

Abre tu terminal, crea una carpeta para el proyecto y dentro ejecuta npm init -y.

Instala todas las dependencias de golpe:

Bash

npm install express node-telegram-bot-api axios cheerio @google/generative-ai dotenv
Instala nodemon como dependencia de desarrollo:

Bash

npm install -D nodemon
Configurar el Entorno:

Crea un archivo llamado .env en la raíz de tu proyecto. Aquí guardarás tus secretos.

TELEGRAM_BOT_TOKEN=TU_TOKEN_DE_BOTFATHER
GEMINI_API_KEY=TU_API_KEY_DE_GOOGLE_AI
Obtén tu clave de Gemini desde [Google AI Studio](https://aistudio.google.com/app/apikey?authuser=1).

Crea un archivo index.js.

"Hola Mundo" del Bot (La primera victoria):

Pídele a Cursor: "Crea un bot de Telegram básico con node-telegram-bot-api que responda '¡Hola, mundo!' cuando reciba el mensaje /start. Carga el token desde un archivo .env."

El código base debería parecerse a esto en index.js:

JavaScript

require('dotenv').config();
const TelegramBot = require('node-telegram-bot-api');

const token = process.env.TELEGRAM_BOT_TOKEN;
const bot = new TelegramBot(token, { polling: true });

bot.onText(/\/start/, (msg) => {
    bot.sendMessage(msg.chat.id, "¡Hola! Envíame /noticias para darte un resumen de El Salvador.");
});

console.log("Bot iniciado...");
Ejecútalo con npx nodemon index.js. ¡Prueba el comando /start en tu bot de Telegram!

Fase 2: El Corazón - Web Scraping (Siguientes 45 minutos)
Esta es la parte más impredecible. Empezaremos con un solo periódico.

Crear la Función de Scraping:

Investiga el objetivo: Abre en tu navegador uno de los sitios (ej. laprensagrafica.com). Haz clic derecho en un titular y selecciona "Inspeccionar". Busca una clase o ID único para los titulares (ej. h2.item-title, a.title-link).

Pídele a Cursor: "Escribe una función asíncrona en Node.js llamada scrapeLPG que use axios para obtener el HTML de 'https://www.laprensagrafica.com/' y cheerio para extraer el texto de todos los elementos con la clase '.titulo-nota-el-salvador'. La función debe devolver un array de strings con los titulares."

El código generado se verá más o menos así:

JavaScript

const axios = require('axios');
const cheerio = require('cheerio');

async function scrapeLPG() {
    try {
        const { data } = await axios.get('https://www.laprensagrafica.com/el-salvador/');
        const $ = cheerio.load(data);
        const headlines = [];
        // La clase puede cambiar, ajústala según tu inspección
        $('.titulo-nota-el-salvador a').each((_idx, el) => {
            const headline = $(el).text();
            headlines.push(headline.trim());
        });
        return headlines.slice(0, 10); // Limitar a 10 para no sobrecargar
    } catch (error) {
        console.error("Error scraping LPG:", error);
        return []; // Devolver vacío si falla
    }
}
Hackathon Pro-Tip: Si el scraping se complica o la página te bloquea, ¡no pierdas tiempo! Crea una función que devuelva titulares falsos (hardcodeados) para que puedas seguir con la parte de IA. El demo debe funcionar a toda costa.

Fase 3: La Magia - Integración con IA (Siguientes 25 minutos)
Crear la Función de Resumen:

Pídele a Cursor: "Escribe una función asíncrona llamada getSummary que reciba un array de titulares. Debe usar la API de Google Gemini (@google/generative-ai) para generar un resumen. El prompt debe instruir al modelo a actuar como un 'analista de noticias experto en El Salvador' y crear un resumen imparcial de máximo 150 palabras. Carga la API key desde .env."

El código se verá así:

JavaScript

const { GoogleGenerativeAI } = require('@google/generative-ai');

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY);

async function getSummary(headlines) {
    if (headlines.length === 0) return "No pude obtener los titulares de hoy.";

    const model = genAI.getGenerativeModel({ model: "gemini-pro" });
    const prompt = `Eres un analista de noticias experto en El Salvador. A partir de los siguientes titulares, genera un resumen conciso e imparcial de máximo 150 palabras sobre el panorama actual del país. Agrupa temas similares. Los titulares son: ${headlines.join(', ')}`;

    try {
        const result = await model.generateContent(prompt);
        const response = await result.response;
        return response.text();
    } catch (error) {
        console.error("Error con la API de Gemini:", error);
        return "Tuve problemas para analizar las noticias con la IA.";
    }
}
Fase 4: Uniendo Todo y Probando (Últimos 30 minutos)
Conectar el Comando /noticias:

Ahora, modifica tu index.js para que el comando /noticias llame a tus nuevas funciones.

Pídele a Cursor: "Modifica el listener del bot para el comando /noticias. Al recibirlo, debe enviar un mensaje de 'Procesando...', luego llamar a scrapeLPG, pasar el resultado a getSummary y finalmente enviar el resumen al usuario. Incluye un try-catch para manejar errores."

El código final se verá así:

JavaScript

// ... (todo tu código anterior: require, funciones, etc.)

bot.onText(/\/noticias/, async (msg) => {
    const chatId = msg.chat.id;
    bot.sendMessage(chatId, 'Analizando las portadas de El Salvador, un momento por favor... 🇸🇻');

    try {
        // Paso 1: Scrape
        const headlines = await scrapeLPG();

        // (Opcional) Si te da tiempo, añade más scrapers y concatena los resultados
        // const headlinesEDH = await scrapeEDH();
        // const allHeadlines = [...headlinesLPG, ...headlinesEDH];

        // Paso 2: IA
        const summary = await getSummary(headlines);

        // Paso 3: Responder
        bot.sendMessage(chatId, summary);

    } catch (error) {
        console.error(error);
        bot.sendMessage(chatId, '¡Ups! Algo salió mal. No pude generar el resumen. Intenta de nuevo más tarde.');
    }
});
Pruebas Finales:

Corre tu npx nodemon index.js si no lo está haciendo ya.

Ve a Telegram y envía /noticias.

Depura cualquier error. ¿El selector del scraper es correcto? ¿Las API keys están bien puestas en el .env?

Ajusta el prompt de Gemini si el resumen no es de tu agrado.