# 🧩 Makaton AI Companion  
**An AI-powered web application for accessible communication — translating Makaton signs and symbols into English using Google Gemini (Cloud and Nano).**

---

## 🧠 Overview  

The **Makaton AI Companion** is a lightweight, privacy-friendly web app that helps educators, parents, and learners interpret **Makaton signs and symbols** using AI.  
It combines **Computer Vision**, **Natural Language Processing (NLP)**, and **Accessibility Design** to describe a symbol and map it to its English meaning.

This project was built as part of my ongoing research into **AI for accessibility and inclusive education**, exploring how multimodal models like **Gemini** can bridge communication gaps for individuals with speech or language difficulties.

---

## 🚀 Features  

✅ **AI-Powered Symbol Recognition** — Uses Google Gemini Cloud API to describe uploaded images in natural language.  
✅ **Offline Mode (Gemini Nano)** — Runs on-device through Chrome Canary’s built-in AI model for private inference.  
✅ **Keyword Mapping Engine** — Matches AI-generated descriptions to Makaton meanings using customizable logic.  
✅ **Speech Output** — Uses the Web Speech API to read the interpreted meaning aloud.  
✅ **Fully Client-Side** — No backend or external database; all processing happens in the browser.  
✅ **Extensible and Open** — Anyone can add new symbols, gestures, or language mappings to expand the tool.  

---

## 🧰 Tech Stack  

| Layer | Technology |
|-------|-------------|
| **Frontend** | HTML5, Tailwind CSS, Vanilla JavaScript (ES Modules) |
| **AI Integration** | Google Gemini Cloud API & Gemini Nano (on-device) |
| **APIs Used** | Web Speech API, Clipboard API, FileReader API |
| **Local Runtime** | Python HTTP server or any static web host |
| **Storage** | Browser Local Storage (for API key) |

---

## ⚙️ Installation and Setup  

Clone or download the repository:

```bash
git clone https://github.com/tayo4christ/makaton-ai-companion.git
cd makaton-ai-companion
```

Run the app locally using Python (or any HTTP server):

```bash
python -m http.server 8080
```

Open your browser and visit:

```
http://localhost:8080/index.html
```

You should see this interface:

![Makaton AI Companion interface showing upload section and AI output panels](https://raw.githubusercontent.com/tayo4christ/makaton-ai-companion/main/assets/app-interface.jpg)

---

## 🔑 Setting Up the Gemini API Key  

1. Go to [Google AI Studio → API Keys](https://aistudio.google.com/app/apikey)  
2. Create a key linked to your Google Cloud project.  
3. Copy it and open the app → click **Settings**.  
4. Paste your key and click **Save**.  

You’ll see this confirmation message:

![Settings modal showing Gemini API key input and confirmation message](https://raw.githubusercontent.com/tayo4christ/makaton-ai-companion/main/assets/api-key-setting.jpg)

> **“API key saved locally. Try Describe again.”**

---

## ⚡ Using Gemini Nano (Offline)  

To use the app offline with **Gemini Nano**:

1. Install **[Chrome Canary](https://www.google.com/chrome/canary/)**.  
2. Go to `chrome://flags/#prompt-api-for-gemini-nano` and enable it.  
3. Relaunch Chrome Canary.  
4. Visit `chrome://components` → Find **Optimization Guide** → Click **Check for update**.  
5. After the download, the app can automatically detect and use Gemini Nano without an API key.

---

## 🧩 Example in Action  

When you upload a Makaton symbol like **“Help”**, the app generates a description such as:

> “The image depicts the sign for ‘help,’ showing one hand with a thumb resting on another palm.”

It then maps that to the English meaning:

> 🗣️ **Help**

| Without Mapping | With Mapping |
|-----------------|---------------|
| ![Screenshot of Makaton AI Companion showing no direct mapping found](https://raw.githubusercontent.com/tayo4christ/makaton-ai-companion/main/assets/Incorrect-demonstration.jpg) | ![Screenshot of Makaton AI Companion showing correct mapping to ‘Help’](https://raw.githubusercontent.com/tayo4christ/makaton-ai-companion/main/assets/correct-demonstration.jpg) |

---

## 🧰 Common Issues and Fixes  

| Issue | Solution |
|-------|-----------|
| **CORS policy error** | Always run from `http://localhost` instead of `file://` |
| **404: model not found** | Use the dynamic model discovery logic in `lib/ai.js` |
| **Script import error** | Check that file names and paths match your HTML imports |
| **API key not detected** | Refresh the page after saving or clear localStorage |

---

## 🧠 What I Learned  

This project helped me explore:  

- How **multimodal AI (text + vision)** can enhance accessibility.  
- How **on-device AI** like Gemini Nano can support **low-resource and privacy-sensitive** learning contexts.  
- How to design inclusive, educational tools that combine **technical innovation with social impact**.  

It also strengthened my understanding of deploying real-world AI prototypes that are **explainable**, **scalable**, and **open for collaboration**.

---

## 🌍 Impact and Relevance  

This project demonstrates:  

- **Technical innovation:** Integrating multimodal AI models for accessibility.  
- **Public benefit:** Supporting inclusive education for learners with speech and language difficulties.  
- **Scalability:** Designed as a modular, privacy-friendly web app that runs locally.  

It directly aligns with **Tech Nation’s “Innovation and Technical Contribution”** criteria, showcasing expertise in **AI application development**, **accessibility tech**, and **multimodal learning systems**.

---

## 💬 Future Work  

- Real-time camera gesture recognition (WebCam + TensorFlow.js).  
- Adaptive learning — the system “learns” new signs from user feedback.  
- Integration with **speech-to-sign translation** for full bi-directional communication.  

---

## 🤝 Contributing  

Contributions are welcome!  
To add new Makaton symbols or improve the mapping logic:

1. Edit `lib/mapping.js` and add new keyword-meaning pairs.  
2. Submit a pull request with examples or improvements.  

---

## 📜 License  

This project is licensed under the **MIT License** — you’re free to use, modify, and build upon it with attribution.

---

## 🌟 Author  

**Omotayo Omoyemi**  
*Researcher in Artificial Intelligence and Education*  

🎓 MSc in Computer Science  
🧠 Research interests: AI for Accessibility, NLP, and Educational Technology  
✍️ [FreeCodeCamp Author Profile](https://www.freecodecamp.org/news/author/tayo4christ/)  
💼 [LinkedIn](https://www.linkedin.com/in/omotayo-emmanuel-omoyemi-mbcs-054484191/)  
💻 [GitHub](https://github.com/tayo4christ)
