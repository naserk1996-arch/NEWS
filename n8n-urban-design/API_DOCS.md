# API Integration Documentation 🔌

This document explains the external APIs utilized by this n8n automation system.

## 1. Google Gemini API

The workflow uses the `gemini-1.5-pro` model to generate articles.

*   **Endpoint:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-pro:generateContent?key={{$env.GEMINI_API_KEY}}`
*   **Method:** `POST`
*   **Headers:** `Content-Type: application/json`
*   **Authentication:** API Key passed in the query string (from `.env`).

### Request Payload (System Instructions & Prompt)
The workflow sends a strict system prompt instructing Gemini to return *only* a JSON object matching this schema:
```json
{
  "title": "",
  "slug": "",
  "meta_title": "",
  "meta_description": "",
  "seo_keywords": [],
  "category": "",
  "country": "",
  "city": "",
  "summary": "",
  "urban_design_analysis": "",
  "design_principles": [],
  "sustainability_analysis": "",
  "lessons_learned": [],
  "future_impacts": "",
  "social_caption": "",
  "image_prompt": "",
  "faq": []
}
```

## 2. WordPress REST API

The workflow automatically creates new posts in WordPress as Drafts.

*   **Endpoint:** `{{$env.WORDPRESS_URL}}/wp-json/wp/v2/posts`
*   **Method:** `POST`
*   **Authentication:** Basic Auth using `WORDPRESS_USERNAME` and `WORDPRESS_APP_PASSWORD` from `.env`.

### Request Payload Map
The JSON output from Gemini is mapped to the WordPress POST request as follows:
*   `title` -> `title`
*   `slug` -> `slug`
*   `content` -> (Constructed HTML string using the various Gemini output fields: summary, analysis, principles, etc.)
*   `excerpt` -> `meta_description`
*   `status` -> `"draft"`

*Note: Taxonomy (categories/tags) and Custom Fields (meta) mapping may require custom code depending on your WordPress theme setup, but standard mapping is provided in the workflow.*
