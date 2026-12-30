<!doctype html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>bloom.py — main()</title>
  <!-- Telegram Mini App SDK -->
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: JetBrains Mono & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      padding: 0;
      background-color: #050507;
      color: #f3f4f6;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      min-height: 100dvh;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow-x: hidden;
    }

    .stage {
      width: 100%;
      max-width: 440px;
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 12px 14px 18px;
      position: relative;
      background: #050507;
    }

    @media (min-height: 820px) and (min-width: 500px) {
      .stage {
        min-height: 820px;
        max-height: 94dvh;
        border-radius: 32px;
        box-shadow: 0 25px 70px rgba(0, 0, 0, 0.9), 0 0 0 1px rgba(255, 255, 255, 0.06);
      }
    }

    .font-mono-code {
      font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
    }

    input[type="range"].bloom-slider {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 4px;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.18);
      outline: none;
      cursor: pointer;
    }

    input[type="range"].bloom-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: #ffffff;
      box-shadow: 0 0 12px rgba(255, 255, 255, 0.85);
      cursor: pointer;
      transition: transform 0.15s ease;
    }

    input[type="range"].bloom-slider::-webkit-slider-thumb:hover {
      transform: scale(1.2);
    }

    input[type="range"].bloom-slider::-moz-range-thumb {
      width: 14px;
      height: 14px;
      border: none;
      border-radius: 50%;
      background: #ffffff;
      box-shadow: 0 0 12px rgba(255, 255, 255, 0.85);
      cursor: pointer;
    }

    .code-line {
      transition: background-color 0.25s ease, opacity 0.25s ease;
      border-left: 2px solid transparent;
    }

    .code-line.active {
      background: rgba(255, 255, 255, 0.06);
      border-left-color: var(--accent, #ff3e8a);
      opacity: 1;
    }

    .code-line:not(.active) {
      opacity: 0.72;
    }

    .recording-mode .hide-on-record {
      opacity: 0;
      pointer-events: none;
      height: 0;
      overflow: hidden;
      margin: 0 !important;
      padding: 0 !important;
      border: none !important;
    }

    .exit-record-btn {
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }

    .recording-mode .exit-record-btn {
      opacity: 0.35;
      pointer-events: auto;
    }

    .recording-mode .exit-record-btn:hover {
      opacity: 1;
    }

    .settings-drawer {
      max-height: 0;
      opacity: 0;
      overflow: hidden;
      transition: max-height 0.28s ease, opacity 0.22s ease;
    }

    .settings-drawer.open {
      max-height:
