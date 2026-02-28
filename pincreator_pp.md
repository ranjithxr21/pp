# 📌 Pinterest Pin Architect Guide

Welcome to the **Pinterest Pin Architect** module of the Gemini Orchestrator! This tool is designed to help you transform ordinary product links (like Amazon, Flipkart, etc.) into highly engaging, viral-ready absolute marketing assets for Pinterest.

---

## 🚀 How It Works

The Pin Architect uses a powerful combination of **web scraping**, **Google Gemini's language models**, and **Meta AI's image/video synthesis** to automate your Pinterest affiliate marketing workflow.

### Step 1: Analyze a Product URL
Instead of writing descriptions manually, the Orchestrator does the heavy lifting:
1. Paste a valid shopping URL into the input field.
2. Click **"Build Pin"** (`Sparkles` icon).
3. The system will use Puppeteer/Cheerio to silently visit the site, grab the product's title, description, and hero images.
4. **Gemini 2.5 Flash** then analyzes this raw data and generates a highly optimized, SEO-friendly Pinterest Title, a compelling Description, and trending Hashtags.

### Step 2: Generate Visual Assets (Image Phase)
A pin is nothing without a thumb-stopping visual. Based on the product data, Gemini automatically writes an optimized `visualPrompt` for an aesthetic, marketing-ready image.
1. Click the **"Generate Image"** button.
2. Select your AI Provider (we recommend `Meta` for highly realistic product shots, or `Gemini` via Veo).
3. The AI generates a 9:16 vertical image tailored perfectly for Pinterest's format.

### Step 3: Animate the Asset (Video Phase)
Static pins are good, but **Idea Pins (Video Pins)** get exponentially more reach on Pinterest's algorithm.
1. Once your static image is generated, click **"Animate via Meta AI"**.
2. The Orchestrator sends the image along with a subtle motion prompt to the Meta AI Video engine.
3. Your static product shot is transformed into a seamless, eye-catching video loop.

---

## 🛠 Features & Capabilities

*   **1-Click Copying:** Click any generated text (Title, Description, Hashtags) to instantly copy it to your clipboard for easy pasting into Pinterest.
*   **Media Downloads:** Download your generated vertical images directly to your local machine as `.png` files.
*   **Video Downloads:** Secure your generated MP4 animations for immediate uploading as Pinterest Idea Pins.
*   **Provider Swapping:** Choose between Google's foundation models or Meta's deep-learning image framework depending on the style you need.

---

## 💡 Pro-Tips for Viral Pins
*   **Test Multiple Images:** Don't settle for the very first generated image! Click "Generate Image" a few times to get variations of the product shot before animating.
*   **Consistency is Key:** Use the Pin Architect to create 3-5 different visual variations of the *same* product link. Pinterest algorithms favor fresh, diverse imagery linking back to the same high-quality source!
*   **Network Check:** If you receive a "Failed to fetch" error during image or video generation, ensure you have ran the `start_servers.bat` script to boot both your Node Storage backend and the Meta AI Python proxy!

Happy Pinning! 🎯

---

## 🔒 Privacy & Usage Policy
The Pinterest Pin Architect is built with data privacy in mind:
*   **Web Scraping Scope:** The tool scrapes data *only* from the specific product URLs you provide manually. It does not actively crawl or monitor your browser activity.
*   **Local Storage:** All Generated assets (images, videos, metadata) are stored locally on your machine within the `/storage/` directory managed by your own server.
*   **API Usage:** Your Prompts, URL parameters, and generated text are submitted to the Google Gemini and Meta AI API endpoints based on your own API Keys & session configurations. Please consult the [Google Cloud Platform Terms](https://cloud.google.com/terms) and [Meta AI Policies](https://ai.meta.com/policies/) for insight into how those models retain data.
*   **No Telemetry:** We do not track or log what products you are building pins for or your affiliate performance. Your marketing data belongs to you.
