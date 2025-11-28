📝 Project Truth: Resilient Grounded Summarizer

This single-file web application demonstrates professional-grade integration with the Gemini API, focusing on API Resilience through exponential backoff and Factual Grounding using real-time search data.

✨ Core Features

1. API Resilience (Exponential Backoff)

The application utilizes a fetchWithRetry function that implements an Exponential Backoff strategy. This critical feature ensures:

Error Tolerance: Automatically retries API calls that fail due to transient network issues, rate limits (HTTP 429), or server errors (HTTP 5xx).

Controlled Retries: The delay between retries increases exponentially (e.g., 1s, 2s, 4s...) to avoid overwhelming the service, and includes a random jitter component for staggered requests.

User Feedback: The UI displays the current retry attempt count during the backoff period.

2. Factual Grounding & Citation

The model is constrained to base its response on current, verifiable information:

Search Grounding: The API payload explicitly includes the Google Search tool, forcing the model (gemini-2.5-flash-preview-09-2025) to generate text rooted in real-time web results.

Source Integrity: The application parses the groundingMetadata from the API response to extract and display the exact titles and URIs of the web sources used to create the summary, maintaining transparency and trust.

💻 Technology Stack

Frontend: HTML5, Vanilla JavaScript (for resilience and API logic)

Styling: Tailwind CSS (via CDN)

LLM Integration: Gemini API (gemini-2.5-flash-preview-09-2025 model)

🛠 Implementation Details

The core functionality resides in the fetchWithRetry JavaScript function, which encapsulates the retry loop and delay calculation:

// Example of the Exponential Backoff logic implemented
async function fetchWithRetry(url, options, maxRetries) {
    for (let i = 0; i < maxRetries; i++) {
        // ... try/catch block for fetch ...
        const delay = Math.pow(2, i) * 1000 + Math.random() * 500;
        await new Promise(resolve => setTimeout(resolve, delay));
    }
    // ... throw error if all retries fail ...
}


The API payload structure for enabling grounding:

{
  "contents": [ ... ],
  "tools": [{ "google_search": {} }], 
  "systemInstruction": [ ... ]
}
