<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BooBoo Top-Up Shop</title>
  <style>
    :root {
      --bg: #0b1220;
      --card: #111827;
      --card-2: #0f172a;
      --border: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 16px;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
    }
    .wrap {
      max-width: 480px;
      margin: 0 auto;
    }
    .header {
      text-align: center;
      margin-bottom: 14px;
    }
    .header h1 {
      margin: 0;
      font-size: 1.35rem;
    }
    .header p {
      margin: 4px 0 0;
      font-size: 0.85rem;
      color: var(--muted);
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 14px;
    }
    .section-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--accent);
      margin-bottom: 12px;
    }
    .game-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 8px;
      margin-bottom: 12px;
    }
    .pkg-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
      margin-top: 6px;
    }
    .choice-btn {
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 8px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      text-align: center;
      transition: 0.15s ease;
    }
    .choice-btn img {
      width: 36px;
      height: 36px;
      object-fit: cover;
      border-radius: 8px;
      display: block;
      margin: 0 auto 6px;
    }
    .choice-btn.active {
      border-color: var(--accent);
      background: rgba(56, 189, 248, 0.16);
      color: #e0f2fe;
    }
    .field {
      margin-top: 12px;
    }
    label {
      display: block;
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 6px;
    }
    input {
      width: 100%;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 11px 12px;
      font-size: 0.95rem;
      outline: none;
    }
    input:focus {
      border-color: var(--accent);
    }
    .summary-box {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 10px;
      background: var(--card-2);
      border: 1px dashed var(--border);
      font-size: 0.85rem;
      color: #cbd5e1;
      line-height: 1.5;
    }
    .copy-btn {
      width: 100%;
      margin-top: 10px;
      padding: 11px 14px;
      border: none;
      border-radius: 10px;
      background: #0284c7;
      color: #fff;
      font-size: 0.9rem;
      font-weight: 700;
      cursor: pointer;
    }
    .qr-box {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      text-align: center;
    }
    .qr-box img {
      width: 190px;
      max-width: 100%;
      border-radius: 12px;
      border: 1px solid var(--border
