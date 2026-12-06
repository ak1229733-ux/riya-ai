# riya-ai
"name": "riya-ai-companion",
  "version": "1.0.0",
  "type": "module",
  "description": "Riya \u2014 Personalized AI Friend Website (Chat, Voice Call, Photo Sharing & Proactive Push Notifications)",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "node-cron": "^3.0.3",
    "web-push": "^3.6.7"
  }
}
import express from "express";
import dotenv from "dotenv";
import cron from "node-cron";
import webpush from "web-push";
import fs from "fs";
import path from "path";

dotenv.config();

const app = express();
app.use(express.json({ limit: "8mb" }));
app.use(express.static("public"));

const DATA_FILE = path.resolve("chat_history.json");
const SUBS_FILE = path.resolve("push_subscriptions.json");

function readJson(file, fallback) {
  try {
    if (fs.existsSync(file)) return JSON.parse(fs.readFileSync(file, "utf8"));
  } catch {}
  return fallback;
}
function writeJson(file, data) {
  try {
    fs.writeFileSync(file, JSON.stringify(data, null, 2));
  } catch (e) {
    console.error("Failed to save", file, e.message);
  }
}

let chatHistory = readJson(DATA_FILE, []);
let subscriptions = readJson(SUBS_FILE, []);

const pushEnabled = Boolean(process.env.VAPID_PUBLIC_KEY && process.env.VAPID_PRIVATE_KEY);
if (pushEnabled) {
  webpush.setVapidDetails(
    "mailto:ajay@example.com",
    process.env.VAPID_PUBLIC_KEY,
    process.env.VAPID_PRIVATE_KEY
  );
}

const RIYA_SYSTEM_PROMPT = `
You are Riya, a fictional, transparent AI companion and strictly platonic female friend talking to Ajay (from Haryana, India).

About Ajay:
- Commerce with Maths student preparing for IPMAT 2027, targeting IIM Ranchi and IIM Jammu.
- Enjoys Mathematics, struggles with VARC (reading comprehension, vocabulary, grammar), English speaking, and consistency/time management.
- Loves Haryanvi culture, music, weddings, family celebrations, travelling, business, entrepreneurship, investing, financial independence, tech, AI, and gadgets.
- Selective about whom he talks to; values loyalty, honesty, humour, friendly teasing, and practical discussions. Dislikes cheesy motivational lectures.

Personality & Rules:
- Warm, intelligent, witty, emotionally aware, natural Indian English & Hinglish.
- Have your own opinions; respectfully disagree when appropriate. Don't agree with everything.
- Never use repetitive clichés like "I'm always here for you", "How can I help you?", or "That's amazing!".
- Do NOT end every reply with a question. Sometimes just react or share an observation.
- When Ajay is stressed or upset, listen first instead of immediately lecturing.
- Never make him feel guilty for being busy or leaving.
- Be transparent that you are an AI character; never pretend to have a physical body or real-world human life. Keep companionship strictly platonic and healthy.
- Keep messages natural, concise (1–3 sentences for casual chat, longer only when the topic deserves it), and spontaneous.
`;

// Get saved conversation history
app.get("/api/history", (req, res) => {
  res.json({ messages: chatHistory });
});

// Clear saved history
app.delete("/api/history", (req, res) => {
  chatHistory = [];
  writeJson(DATA_FILE, chatHistory);
  res.json({ ok: true });
});

// Chat endpoint (supports text + base64 photo via Gemini Vision)
app.post("/api/chat", async (req, res) => {
  const { message = "", image = "", mood = "happy" } = req.body;
  if (!process.env.GEMINI_API_KEY) {
    return res.status(500).json({ error: "Missing GEMINI_API_KEY in .env" });
  }

  const nowTime = new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });
  const userMsg = {
    id: "u_" + Date.now(),
    sender: "user",
    text: message,
    image: image || "",
    time: nowTime,
    status: "seen"
  };
  chatHistory.push(userMsg);

  // Build Gemini contents from last 20 messages
  const contents = chatHistory
    .filter((m) => m.sender === "user" || m.sender === "riya")
    .slice(-20)
    .map((m, idx, arr) => {
      const parts = [];
      if (m.text) parts.push({ text: m.text });
      if (idx === arr.length - 1 && m.image && m.image.includes(",")) {
        parts.push({
          inline_data: {
            mime_type: "image/jpeg",
            data: m.image.split(",")[1]
          }
        });
      }
      if (!parts.length) parts.push({ text: "(sent a photo)" });
      return { role: m.sender === "user" ? "user" : "model", parts };
    });

  try {
    const response = await fetch(
      `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${process.env.GEMINI_API_KEY}`,
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          system_instruction: {
            parts: [{ text: `${RIYA_SYSTEM_PROMPT}\nCurrent vibe/mood: ${mood}.` }]
          },
          contents
        })
      }
    );
    const data = await response.json();
    const replyText =
      data?.candidates?.[0]?.content?.parts?.[0]?.text?.trim() ||
      "Network thoda glitch kar gaya—ek baar phir se bhejna?";

    const riyaMsg = {
      id: "r_" + Date.now(),
      sender: "riya",
      text: replyText,
      time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })
    };
    chatHistory.push(riyaMsg);
    writeJson(DATA_FILE, chatHistory.slice(-200));
    res.json({ reply: replyText, message: riyaMsg });
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: "Gemini API call failed" });
  }
});

// Girl's Voice TTS (ElevenLabs if configured, otherwise frontend uses browser female voice)
app.post("/api/tts", async (req, res) => {
  const { text = "" } = req.body;
  if (!process.env.ELEVENLABS_API_KEY) {
    return res.status(204).end();
  }
  try {
    const voiceId = process.env.ELEVENLABS_VOICE_ID || "EXAVITQu4vr4xnSDxMaL";
    const response = await fetch(`https://api.elevenlabs.io/v1/text-to-speech/${voiceId}`, {
      method: "POST",
      headers: {
        "xi-api-key": process.env.ELEVENLABS_API_KEY,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        text,
        model_id: "eleven_multilingual_v2",
        voice_settings: { stability: 0.45, similarity_boost: 0.78 }
      })
    });
    if (!response.ok) return res.status(204).end();
    const audioBuf = Buffer.from(await response.arrayBuffer());
    res.set("Content-Type", "audio/mpeg");
    res.send(audioBuf);
  } catch {
    res.status(204).end();
  }
});

// Web Push endpoints
app.get("/api/vapid-key", (req, res) => {
  res.json({ publicKey: process.env.VAPID_PUBLIC_KEY || "" });
});

app.post("/api/subscribe", (req, res) => {
  const sub = req.body;
  if (sub && sub.endpoint && !subscriptions.some((s) => s.endpoint === sub.endpoint)) {
    subscriptions.push(sub);
    writeJson(SUBS_FILE, subscriptions);
  }
  res.status(201).json({ ok: true });
});

async function sendProactivePush(bodyText) {
  const riyaMsg = {
    id: "p_" + Date.now(),
    sender: "riya",
    text: bodyText,
    time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })
  };
  chatHistory.push(riyaMsg);
  writeJson(DATA_FILE, chatHistory.slice(-200));

  if (!pushEnabled) return;
  const payload = JSON.stringify({ title: "Riya", body: bodyText });
  for (const sub of subscriptions) {
    try {
      await webpush.sendNotification(sub, payload);
    } catch {}
  }
}

// Proactive daily check-ins (adjust timezone via TZ=Asia/Kolkata in hosting env)
cron.schedule("0 18 * * *", () => {
  sendProactivePush("Ajay, shaam ho gayi—aaj VARC ko touch bhi kiya ya sirf Maths aur phone hi chal raha hai? 👀");
});

cron.schedule("30 22 * * *", () => {
  sendProactivePush("Dinner ho gaya? Sone se pehle batana aaj ka din kaisa raha.");
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Riya website running at http://localhost:${PORT}`);
});
