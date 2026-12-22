# CapableIA — reglas para agentes

Bot de WhatsApp («Yoshi») en Node.js con memoria en Pinecone. Sin desarrollo activo desde abril de 2026.
La arquitectura y las decisiones están en `GEMINI.md`; el uso, en `README.md`.

- **Este repo es público.** Nunca subas `.env`, `google-key.json`, `.wwebjs_auth/`, `group_history.json`,
  `group_summaries.json` ni textos o nombres del grupo.
- No inicies el bot (`npm start`, `npm run dev`) sin que David lo pida: se conecta a una cuenta real de
  WhatsApp y consume APIs de pago.
- La personalidad va en `.env` (`BOT_INSTRUCTIONS`), no en el código.
- No hay pruebas automáticas: `npm test` falla a propósito. Di qué comprobaste y qué no.
- Cambios en una rama y con PR.
