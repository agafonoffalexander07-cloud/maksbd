<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Birthday Verification System</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=Space+Grotesk:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #fff8ee;
      --bg-deep: #fdebd7;
      --panel: rgba(255, 255, 255, 0.72);
      --text: #16302a;
      --muted: rgba(22, 48, 42, 0.72);
      --soft: rgba(22, 48, 42, 0.38);
      --line: rgba(59, 191, 150, 0.16);
      --mint: #38cfa6;
      --mint-strong: #1cb88e;
      --gold: #ffcb69;
      --peach: #ffb891;
      --rose: #ff8dc0;
      --shadow: 0 24px 70px rgba(180, 113, 74, 0.16);
      --radius: 28px;
      --ease: cubic-bezier(0.22, 1, 0.36, 1);
    }

    * {
      box-sizing: border-box;
    }

    html, body {
      min-height: 100%;
    }

    body {
      margin: 0;
      font-family: "Space Grotesk", system-ui, sans-serif;
      color: var(--text);
      background:
        radial-gradient(circle at top left, rgba(255, 203, 105, 0.34), transparent 24%),
        radial-gradient(circle at 84% 14%, rgba(56, 207, 166, 0.18), transparent 22%),
        radial-gradient(circle at 70% 78%, rgba(255, 141, 192, 0.16), transparent 25%),
        linear-gradient(180deg, #fffdf8 0%, #fff7ec 36%, #f8fff7 100%);
      overflow-x: hidden;
    }

    body::before,
    body::after {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: -3;
    }

    body::before {
      background:
        linear-gradient(rgba(56, 207, 166, 0.045) 1px, transparent 1px),
        linear-gradient(90deg, rgba(56, 207, 166, 0.045) 1px, transparent 1px);
      background-size: 48px 48px;
      mask-image: radial-gradient(circle at center, black 48%, transparent 100%);
      opacity: 0.5;
    }

    body::after {
      background: radial-gradient(circle, rgba(56, 207, 166, 0.2) 0.8px, transparent 0.8px);
      background-size: 14px 14px;
      opacity: 0.08;
      z-index: -2;
    }

    #celebrationCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 8;
    }

    .app {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: max(18px, env(safe-area-inset-top)) max(14px, env(safe-area-inset-right)) max(18px, env(safe-area-inset-bottom)) max(14px, env(safe-area-inset-left));
      position: relative;
      isolation: isolate;
    }

    .app::before,
    .app::after {
      content: "";
      position: absolute;
      width: 28rem;
      height: 28rem;
      border-radius: 50%;
      filter: blur(24px);
      opacity: 0.22;
      pointer-events: none;
      z-index: -1;
    }

    .app::before {
      top: 12%;
      left: max(4%, calc(50% - 42rem));
      background: rgba(255, 203, 105, 0.34);
      animation: drift 10s ease-in-out infinite;
    }

    .app::after {
      right: max(2%, calc(50% - 38rem));
      bottom: 10%;
      background: rgba(255, 141, 192, 0.2);
      animation: drift 13s ease-in-out infinite reverse;
    }

    .shell {
      width: min(100%, 920px);
      min-height: 720px;
      background:
        linear-gradient(180deg, rgba(255, 255, 255, 0.82), rgba(255, 248, 238, 0.7)),
        var(--panel);
      border: 1px solid rgba(255, 255, 255, 0.78);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow: hidden;
      position: relative;
      backdrop-filter: blur(20px);
      transition: transform 500ms var(--ease), border-color 400ms ease, box-shadow 400ms ease;
    }

    .shell::before {
      content: "";
      position: absolute;
      inset: 0;
      background:
        linear-gradient(120deg, rgba(255, 203, 105, 0.12), transparent 24%, transparent 76%, rgba(56, 207, 166, 0.08)),
        radial-gradient(circle at top right, rgba(56, 207, 166, 0.14), transparent 26%);
      pointer-events: none;
    }

    .shell.finalized {
      border-color: rgba(56, 207, 166, 0.28);
      box-shadow: 0 28px 80px rgba(180, 113, 74, 0.18), 0 0 0 1px rgba(56, 207, 166, 0.08);
      transform: translateY(-4px);
    }

    .shell.secret {
      animation: secretPulse 680ms ease;
    }

    .shell-inner {
      padding: 22px 22px 18px;
      display: flex;
      flex-direction: column;
      min-height: 720px;
      position: relative;
      z-index: 1;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin-bottom: 18px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 16px;
      min-width: 0;
    }

    .brand-mark {
      width: 48px;
      height: 48px;
      border-radius: 16px;
      background:
        radial-gradient(circle at 30% 30%, rgba(255, 255, 255, 0.48), transparent 34%),
        linear-gradient(145deg, rgba(255, 203, 105, 0.42), rgba(56, 207, 166, 0.3));
      border: 1px solid rgba(56, 207, 166, 0.24);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.28), 0 0 24px rgba(255, 203, 105, 0.2);
      position: relative;
      overflow: hidden;
    }

    .brand-mark::before,
    .brand-mark::after {
      content: "";
      position: absolute;
      border-radius: 999px;
      background: var(--mint);
      box-shadow: 0 0 14px rgba(56, 207, 166, 0.36);
    }

    .brand-mark::before {
      width: 18px;
      height: 2px;
      left: 14px;
      top: 22px;
    }

    .brand-mark::after {
      width: 2px;
      height: 18px;
      left: 22px;
      top: 14px;
    }

    .eyebrow {
      margin: 0 0 6px;
      color: var(--muted);
      font: 500 0.73rem/1.1 "IBM Plex Mono", monospace;
      text-transform: uppercase;
      letter-spacing: 0.16em;
    }

    h1 {
      margin: 0;
      font-size: clamp(1.65rem, 4vw, 2.7rem);
      line-height: 0.96;
      cursor: default;
      user-select: none;
    }

    .clock {
      min-width: 100px;
      padding: 10px 14px;
      border-radius: 999px;
      border: 1px solid rgba(56, 207, 166, 0.16);
      background: rgba(255, 253, 248, 0.8);
      color: var(--muted);
      font: 500 0.85rem/1 "IBM Plex Mono", monospace;
      text-align: center;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.04);
    }

    .system-strip {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      padding: 14px 16px;
      border-radius: 20px;
      background: rgba(255, 253, 248, 0.7);
      border: 1px solid var(--line);
      margin-bottom: 18px;
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 10px 14px;
      border-radius: 999px;
      background: rgba(255, 252, 247, 0.74);
      color: var(--text);
      font: 500 0.8rem/1 "IBM Plex Mono", monospace;
      letter-spacing: 0.03em;
      border: 1px solid rgba(56, 207, 166, 0.18);
      box-shadow: 0 10px 24px rgba(56, 207, 166, 0.08);
    }

    .status-pill::before {
      content: "";
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: var(--mint);
      box-shadow: 0 0 0 0 rgba(56, 207, 166, 0.3);
      animation: pulseDot 1.8s infinite;
      flex: none;
    }

    .step-text {
      color: var(--muted);
      font: 500 0.8rem/1 "IBM Plex Mono", monospace;
      text-transform: uppercase;
      letter-spacing: 0.12em;
    }

    .meter-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }

    .meter {
      padding: 14px;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.62);
      border: 1px solid rgba(56, 207, 166, 0.12);
    }

    .meter-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 10px;
      color: var(--muted);
      font-size: 0.85rem;
    }

    .meter-head strong {
      color: var(--text);
      font-weight: 600;
      font-family: "IBM Plex Mono", monospace;
    }

    .meter-track {
      height: 10px;
      border-radius: 999px;
      background: rgba(22, 48, 42, 0.08);
      overflow: hidden;
      position: relative;
    }

    .meter-fill {
      position: absolute;
      inset: 0 auto 0 0;
      width: 40%;
      border-radius: inherit;
      background: linear-gradient(90deg, rgba(255, 203, 105, 0.95), rgba(56, 207, 166, 0.96), rgba(255, 141, 192, 0.88));
      box-shadow: 0 0 20px rgba(56, 207, 166, 0.2);
      transition: width 480ms var(--ease);
    }

    .screen {
      display: none;
      flex: 1;
      min-height: 0;
    }

    .screen.active {
      display: flex;
      flex-direction: column;
      animation: fadeScreen 540ms var(--ease);
    }

    .boot {
      justify-content: center;
    }

    .boot-card {
      margin: auto;
      width: min(100%, 680px);
      padding: clamp(24px, 5vw, 34px);
      border-radius: 28px;
      background: rgba(255, 255, 255, 0.72);
      border: 1px solid rgba(255, 255, 255, 0.8);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.74);
    }

    .boot-card h2 {
      margin: 0 0 10px;
      font-size: clamp(1.3rem, 3vw, 2rem);
    }

    .boot-card p {
      margin: 0 0 24px;
      color: var(--muted);
      line-height: 1.5;
    }

    .boot-lines {
      display: grid;
      gap: 12px;
      margin-bottom: 24px;
    }

    .boot-line {
      min-height: 1.35rem;
      color: var(--text);
      font: 500 0.98rem/1.35 "IBM Plex Mono", monospace;
      opacity: 0.26;
      transition: opacity 300ms ease;
    }

    .boot-line.visible {
      opacity: 1;
    }

    .boot-line.done {
      color: rgba(22, 48, 42, 0.76);
    }

    .progress-wrap {
      width: 100%;
      height: 14px;
      border-radius: 999px;
      background: rgba(22, 48, 42, 0.08);
      overflow: hidden;
      border: 1px solid rgba(56, 207, 166, 0.08);
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      border-radius: inherit;
      background: linear-gradient(90deg, rgba(255, 203, 105, 0.96), rgba(56, 207, 166, 1), rgba(255, 141, 192, 0.92));
      transition: width 420ms var(--ease);
      box-shadow: 0 0 18px rgba(56, 207, 166, 0.24);
    }

    .dialog-screen {
      gap: 16px;
    }

    .dialog-frame {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 16px;
      min-height: 0;
      padding: clamp(16px, 4vw, 28px);
      border-radius: 28px;
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.84), rgba(255, 248, 241, 0.92));
      border: 1px solid rgba(255, 255, 255, 0.82);
      position: relative;
      overflow: hidden;
    }

    .dialog-frame::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(180deg, transparent, rgba(255, 203, 105, 0.05));
      pointer-events: none;
    }

    .indicator {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .indicator span {
      width: 10px;
      height: 10px;
      border-radius: 999px;
      background: rgba(22, 48, 42, 0.12);
      border: 1px solid rgba(56, 207, 166, 0.08);
      transition: transform 260ms ease, background 260ms ease, box-shadow 260ms ease;
    }

    .indicator span.done {
      background: rgba(56, 207, 166, 0.46);
    }

    .indicator span.active {
      transform: scale(1.18);
      background: var(--mint);
      box-shadow: 0 0 16px rgba(56, 207, 166, 0.28);
    }

    .analysis-line {
      min-height: 1.2rem;
      color: var(--muted);
      font: 500 0.82rem/1.3 "IBM Plex Mono", monospace;
      letter-spacing: 0.02em;
    }

    .dialog-box {
      display: flex;
      flex-direction: column;
      gap: 16px;
      margin-top: 6px;
      flex: 1;
    }

    .system-label {
      display: inline-flex;
      width: fit-content;
      align-items: center;
      gap: 8px;
      padding: 8px 12px;
      border-radius: 999px;
      background: rgba(245, 255, 252, 0.92);
      border: 1px solid rgba(56, 207, 166, 0.16);
      color: var(--muted);
      font: 500 0.78rem/1 "IBM Plex Mono", monospace;
      text-transform: uppercase;
      letter-spacing: 0.12em;
    }

    .bubble {
      max-width: 100%;
      padding: 22px 22px 20px;
      border-radius: 24px 24px 24px 8px;
      background: rgba(255, 255, 255, 0.92);
      border: 1px solid rgba(255, 203, 105, 0.22);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.78);
      position: relative;
    }

    .bubble p {
      margin: 0;
      min-height: 5.5rem;
      font-size: clamp(1.05rem, 2.6vw, 1.38rem);
      line-height: 1.5;
      letter-spacing: -0.01em;
    }

    .typing::after {
      content: "";
      display: inline-block;
      width: 10px;
      height: 1.1em;
      margin-left: 8px;
      vertical-align: -0.15em;
      background: linear-gradient(180deg, var(--gold), var(--mint));
      border-radius: 2px;
      animation: blink 0.9s steps(1) infinite;
      box-shadow: 0 0 12px rgba(255, 203, 105, 0.4);
    }

    .reaction-box {
      min-height: 72px;
      padding: 14px 16px;
      border-radius: 18px;
      background: rgba(252, 255, 253, 0.8);
      border: 1px solid rgba(56, 207, 166, 0.12);
      color: var(--muted);
      opacity: 0;
      transform: translateY(8px);
      transition: opacity 240ms ease, transform 240ms ease;
    }

    .reaction-box.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .reaction-box.skippable {
      cursor: pointer;
      box-shadow: 0 0 0 1px rgba(56, 207, 166, 0.08), 0 10px 20px rgba(56, 207, 166, 0.06);
    }

    .reaction-label {
      display: block;
      margin-bottom: 10px;
      color: var(--soft);
      font: 500 0.72rem/1 "IBM Plex Mono", monospace;
      text-transform: uppercase;
      letter-spacing: 0.16em;
    }

    .reaction-box p {
      margin: 0;
      min-height: 1.4rem;
      line-height: 1.5;
    }

    .choice-grid {
      display: grid;
      gap: 12px;
      margin-top: auto;
    }

    .choice {
      width: 100%;
      border: 0;
      padding: 16px 18px;
      border-radius: 18px;
      background: linear-gradient(180deg, rgba(255, 251, 246, 0.98), rgba(243, 255, 250, 0.98));
      color: var(--text);
      text-align: left;
      font: 500 1rem/1.25 "Space Grotesk", sans-serif;
      cursor: pointer;
      border: 1px solid rgba(56, 207, 166, 0.16);
      box-shadow: 0 10px 24px rgba(56, 207, 166, 0.08), inset 0 1px 0 rgba(255, 255, 255, 0.7);
      transform: translateY(10px);
      opacity: 0;
      transition: transform 280ms var(--ease), opacity 280ms ease, border-color 220ms ease, box-shadow 220ms ease, background 220ms ease;
    }

    .choice.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .choice:hover,
    .choice:focus-visible {
      outline: none;
      transform: translateY(-2px);
      border-color: rgba(56, 207, 166, 0.38);
      box-shadow: 0 18px 28px rgba(180, 113, 74, 0.14), 0 0 0 1px rgba(56, 207, 166, 0.08);
      background: linear-gradient(180deg, rgba(255, 249, 239, 1), rgba(234, 255, 247, 1));
    }

    .choice.selected {
      border-color: rgba(56, 207, 166, 0.42);
      background: linear-gradient(180deg, rgba(255, 246, 226, 1), rgba(227, 255, 244, 1));
    }

    .choice:disabled {
      cursor: default;
      opacity: 0.55;
      transform: none;
    }

    .final-screen {
      justify-content: center;
      position: relative;
      overflow: hidden;
      padding: clamp(14px, 3vw, 20px);
    }

    .final-panel {
      position: relative;
      margin: auto;
      width: min(100%, 740px);
      padding: clamp(24px, 5vw, 42px);
      border-radius: 30px;
      background:
        radial-gradient(circle at top right, rgba(255, 141, 192, 0.18), transparent 30%),
        radial-gradient(circle at 10% 14%, rgba(255, 203, 105, 0.16), transparent 24%),
        linear-gradient(180deg, rgba(255, 255, 255, 0.92), rgba(253, 245, 234, 0.96));
      border: 1px solid rgba(255, 255, 255, 0.84);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.75), 0 0 90px rgba(255, 203, 105, 0.12);
      overflow: hidden;
    }

    .final-panel::before {
      content: "";
      position: absolute;
      inset: -20% auto auto -12%;
      width: 220px;
      height: 220px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(56, 207, 166, 0.24), transparent 68%);
      filter: blur(8px);
      pointer-events: none;
    }

    .final-hero {
      display: grid;
      grid-template-columns: minmax(220px, 280px) minmax(0, 1fr);
      gap: 22px;
      align-items: start;
      margin-top: 18px;
    }

    .final-photo-wrap {
      position: relative;
      padding: 10px;
      border-radius: 26px;
      background: linear-gradient(145deg, rgba(255, 203, 105, 0.4), rgba(56, 207, 166, 0.22), rgba(255, 141, 192, 0.28));
      box-shadow: 0 20px 42px rgba(180, 113, 74, 0.16);
    }

    .final-photo-wrap::after {
      content: "";
      position: absolute;
      inset: 10px;
      border-radius: 20px;
      border: 1px solid rgba(255, 255, 255, 0.72);
      pointer-events: none;
    }

    .final-photo {
      display: block;
      width: 100%;
      aspect-ratio: 4 / 5;
      object-fit: cover;
      object-position: center;
      border-radius: 20px;
      box-shadow: 0 12px 28px rgba(22, 48, 42, 0.12);
      background: rgba(255, 255, 255, 0.6);
    }

    .final-copy-block {
      min-width: 0;
    }

    .final-badge {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 10px 16px;
      border-radius: 999px;
      border: 1px solid rgba(255, 203, 105, 0.26);
      background: rgba(255, 248, 228, 0.88);
      color: #8e5e11;
      font: 500 0.78rem/1 "IBM Plex Mono", monospace;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }

    .final-badge::before {
      content: "";
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--gold);
      box-shadow: 0 0 14px rgba(255, 203, 105, 0.42);
    }

    .final-title {
      margin: 18px 0 14px;
      font-size: clamp(1.6rem, 4.8vw, 2.7rem);
      line-height: 1.02;
      letter-spacing: -0.03em;
      max-width: 14ch;
      overflow-wrap: normal;
      word-break: keep-all;
      text-wrap: balance;
    }

    .final-copy {
      margin: 0;
      max-width: 58ch;
      color: var(--muted);
      font-size: clamp(1rem, 2.3vw, 1.1rem);
      line-height: 1.7;
      white-space: pre-wrap;
    }

    .summary-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 12px;
      margin: 24px 0 18px;
    }

    .summary-card {
      padding: 16px;
      border-radius: 20px;
      background: rgba(255, 255, 255, 0.66);
      border: 1px solid rgba(56, 207, 166, 0.12);
    }

    .summary-card span {
      display: block;
      margin-bottom: 8px;
      color: var(--soft);
      font: 500 0.74rem/1 "IBM Plex Mono", monospace;
      text-transform: uppercase;
      letter-spacing: 0.14em;
    }

    .summary-card strong {
      font-size: 1.32rem;
      letter-spacing: -0.03em;
    }

    .respect-row {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      margin-top: 24px;
    }

    .respect-button,
    .restart-button,
    .download-button {
      border: 0;
      border-radius: 18px;
      padding: 14px 20px;
      cursor: pointer;
      font: 600 0.98rem/1.1 "Space Grotesk", sans-serif;
      text-decoration: none;
      text-align: center;
      transition: transform 240ms var(--ease), box-shadow 240ms ease, background 240ms ease;
    }

    .respect-button {
      background: linear-gradient(135deg, rgba(255, 213, 118, 0.92), rgba(255, 183, 81, 0.92));
      color: #25322d;
      box-shadow: 0 18px 40px rgba(255, 183, 81, 0.2);
    }

    .restart-button {
      background: rgba(255, 255, 255, 0.72);
      color: var(--text);
      border: 1px solid rgba(56, 207, 166, 0.16);
    }

    .download-button {
      background: rgba(245, 255, 252, 0.92);
      color: var(--text);
      border: 1px solid rgba(255, 203, 105, 0.28);
      box-shadow: 0 10px 24px rgba(255, 203, 105, 0.08);
    }

    .respect-button:hover,
    .restart-button:hover,
    .download-button:hover,
    .respect-button:focus-visible,
    .restart-button:focus-visible,
    .download-button:focus-visible {
      outline: none;
      transform: translateY(-2px);
    }

    .respect-button:disabled {
      opacity: 0.72;
      cursor: default;
      transform: none;
    }

    .respect-message {
      flex: 1 1 240px;
      min-height: 1.5rem;
      margin: 0;
      color: #ffe8b7;
      line-height: 1.5;
      opacity: 0;
      transform: translateY(8px);
      transition: opacity 260ms ease, transform 260ms ease;
    }

    .respect-message.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .final-note {
      margin-top: 18px;
      color: rgba(22, 48, 42, 0.42);
      font: 500 0.72rem/1.4 "IBM Plex Mono", monospace;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .toast {
      position: fixed;
      left: 50%;
      bottom: 22px;
      transform: translate(-50%, 24px);
      opacity: 0;
      width: min(calc(100% - 24px), 520px);
      padding: 14px 18px;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.95);
      border: 1px solid rgba(56, 207, 166, 0.16);
      box-shadow: var(--shadow);
      color: var(--text);
      text-align: center;
      font-size: 0.95rem;
      line-height: 1.45;
      pointer-events: none;
      transition: opacity 240ms ease, transform 240ms ease;
      z-index: 10;
    }

    .toast.show {
      opacity: 1;
      transform: translate(-50%, 0);
    }

    .tiny-hint {
      margin-top: 12px;
      text-align: right;
      color: rgba(22, 48, 42, 0.24);
      font: 500 0.68rem/1.2 "IBM Plex Mono", monospace;
      letter-spacing: 0.1em;
      user-select: none;
    }

    @keyframes blink {
      50% {
        opacity: 0;
      }
    }

    @keyframes pulseDot {
      70% {
        box-shadow: 0 0 0 10px rgba(56, 207, 166, 0);
      }
      100% {
        box-shadow: 0 0 0 0 rgba(56, 207, 166, 0);
      }
    }

    @keyframes fadeScreen {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes drift {
      50% {
        transform: translate3d(0, -12px, 0) scale(1.04);
      }
    }

    @keyframes secretPulse {
      0%,
      100% {
        transform: translateY(0);
      }
      35% {
        transform: translateY(-3px) scale(1.008);
      }
      70% {
        transform: translateY(0);
      }
    }

    @media (max-width: 780px) {
      .shell {
        min-height: calc(100vh - 8px);
        border-radius: 24px;
      }

      .shell-inner {
        min-height: calc(100vh - 8px);
        padding: 18px 18px 16px;
      }

      .meter-grid,
      .summary-grid {
        grid-template-columns: 1fr;
      }

      .topbar {
        align-items: flex-start;
        flex-direction: column;
      }

      .brand {
        align-items: flex-start;
        width: 100%;
      }

      .clock {
        min-width: 88px;
        align-self: flex-end;
      }

      .system-strip {
        padding: 12px 14px;
      }

      .dialog-frame,
      .boot-card,
      .final-panel {
        padding: 20px 18px;
      }

      .final-hero {
        grid-template-columns: 1fr;
        gap: 18px;
      }

      .final-photo-wrap {
        max-width: 340px;
      }

      .bubble {
        padding: 20px 18px 18px;
      }

      .bubble p {
        min-height: 5.8rem;
        font-size: 1.06rem;
      }

      .choice {
        min-height: 58px;
      }
    }

    @media (max-width: 560px) {
      .app {
        padding: max(10px, env(safe-area-inset-top)) max(10px, env(safe-area-inset-right)) max(10px, env(safe-area-inset-bottom)) max(10px, env(safe-area-inset-left));
      }

      .shell-inner {
        padding: 12px 12px 10px;
      }

      .system-strip,
      .meter,
      .dialog-frame,
      .boot-card,
      .final-panel {
        border-radius: 22px;
      }

      .bubble {
        padding: 18px 14px 16px;
      }

      .bubble p {
        min-height: 5.2rem;
        font-size: 1rem;
        line-height: 1.42;
      }

      .choice {
        padding: 16px 15px;
        border-radius: 16px;
        font-size: 0.96rem;
      }

      .respect-row {
        flex-direction: column;
        align-items: stretch;
      }

      .topbar {
        gap: 12px;
      }

      .brand {
        gap: 12px;
      }

      .brand-mark {
        width: 42px;
        height: 42px;
        border-radius: 14px;
      }

      .status-pill,
      .system-label,
      .clock {
        font-size: 0.74rem;
      }

      .reaction-box,
      .meter,
      .summary-card {
        padding: 14px;
      }

      .final-title {
        font-size: clamp(1.35rem, 6.5vw, 1.9rem);
        max-width: 100%;
      }

      .final-copy {
        font-size: 0.98rem;
        line-height: 1.62;
      }

      .final-photo-wrap {
        max-width: 100%;
        padding: 8px;
        border-radius: 20px;
      }

      .final-photo,
      .final-photo-wrap::after {
        border-radius: 16px;
      }

      .respect-button,
      .restart-button,
      .download-button {
        width: 100%;
        min-height: 54px;
      }
    }

    @media (max-width: 420px) {
      .shell {
        border-radius: 20px;
      }

      h1 {
        font-size: 1.45rem;
      }

      .final-title {
        font-size: 1.28rem;
        line-height: 1.08;
        letter-spacing: -0.02em;
      }

      .eyebrow,
      .step-text,
      .final-note,
      .tiny-hint {
        letter-spacing: 0.08em;
      }

      .indicator {
        gap: 8px;
      }

      .indicator span {
        width: 9px;
        height: 9px;
      }

      .boot-card h2 {
        font-size: 1.2rem;
      }
    }
  </style>
</head>
<body>
  <canvas id="celebrationCanvas"></canvas>

  <main class="app">
    <section class="shell" id="shell">
      <div class="shell-inner">
        <header class="topbar">
          <div class="brand">
            <div class="brand-mark" aria-hidden="true"></div>
            <div>
              <p class="eyebrow">Birthday Verification System</p>
              <h1 id="panelTitle">Проверка именинника</h1>
            </div>
          </div>
          <div class="clock" id="clock">--:--</div>
        </header>

        <div class="system-strip">
          <div class="status-pill" id="statusPill">Инициализация протокола</div>
          <div class="step-text" id="stepText">Загрузка системы</div>
        </div>

        <section class="meter-grid" aria-label="Показатели анализа">
          <article class="meter">
            <div class="meter-head">
              <span>Праздничность</span>
              <strong id="festiveValue">46%</strong>
            </div>
            <div class="meter-track"><div class="meter-fill" id="festiveFill"></div></div>
          </article>
          <article class="meter">
            <div class="meter-head">
              <span>Харизма</span>
              <strong id="charismaValue">52%</strong>
            </div>
            <div class="meter-track"><div class="meter-fill" id="charismaFill"></div></div>
          </article>
          <article class="meter">
            <div class="meter-head">
              <span>Готовность к торту</span>
              <strong id="cakeValue">61%</strong>
            </div>
            <div class="meter-track"><div class="meter-fill" id="cakeFill"></div></div>
          </article>
        </section>

        <section class="screen boot active" id="bootScreen">
          <div class="boot-card">
            <h2>Подключение к системе поздравления</h2>
            <p>Идёт официальная процедура поиска главного героя дня. Пожалуйста, не паникуйте. Или паникуйте красиво.</p>
            <div class="boot-lines" id="bootLines" aria-live="polite"></div>
            <div class="progress-wrap" aria-hidden="true">
              <div class="progress-bar" id="bootProgress"></div>
            </div>
          </div>
        </section>

        <section class="screen dialog-screen" id="dialogScreen">
          <div class="dialog-frame">
            <div class="indicator" id="stepIndicator" aria-hidden="true"></div>
            <div class="analysis-line" id="analysisLine">Сбор данных для первого сканирования...</div>

            <div class="dialog-box">
              <div class="system-label">Система</div>
              <div class="bubble">
                <p id="promptText" class="typing" aria-live="polite"></p>
              </div>

              <div class="reaction-box" id="reactionBox">
                <span class="reaction-label">Реакция системы</span>
                <p id="reactionText"></p>
              </div>

              <div class="choice-grid" id="choiceGrid"></div>
            </div>
          </div>
          <div class="tiny-hint">двойной клик по заголовку иногда приводит к странно приятным последствиям</div>
        </section>

        <section class="screen final-screen" id="finalScreen">
          <div class="final-panel">
            <div class="final-badge">Статус подтверждён</div>
            <div class="final-hero">
              <div class="final-photo-wrap">
                <img class="final-photo" src="./maks.png" alt="Максим" loading="eager">
              </div>
              <div class="final-copy-block">
                <h2 class="final-title" id="finalTitle">С днём рождения!</h2>
                <p class="final-copy" id="finalCopy"></p>
              </div>
            </div>

            <div class="summary-grid" id="summaryGrid"></div>

            <div class="respect-row">
              <button class="respect-button" id="respectButton" type="button">Нажать для уважения</button>
              <button class="restart-button" id="restartButton" type="button">Пройти ещё раз</button>
              <a class="download-button" href="./maks.mp3" download="maks.mp3">Скачать песню</a>
              <p class="respect-message" id="respectMessage"></p>
            </div>

            <div class="final-note" id="finalNote">Праздничный протокол завершён успешно.</div>
            <audio id="finalAudio" preload="auto" src="./maks.mp3"></audio>
          </div>
        </section>
      </div>
    </section>
  </main>

  <div class="toast" id="toast"></div>

  <script>
    const birthdayName = "Максим";

    const loadingLines = [
      "Подключение к системе поздравления...",
      "Поиск именинника...",
      `Найден объект: ${birthdayName}. Уровень праздничности выше нормы.`,
      "Проверка тортоустойчивости...",
      "Система сообщает: можно начинать."
    ];

    const steps = [
      {
        title: "Подтверждение личности",
        analysis: "Сканирование лица, вайба и подозрительно уверенной походки...",
        prompt: `Подтвердите, что перед системой действительно ${birthdayName}, официальный главный герой сегодняшнего дня.`,
        options: [
          { label: "Да, это я", reaction: "Совпадение подтверждено. Главный герой найден без лишней драмы.", effect: { festive: 8, charisma: 4, cake: 2 } },
          { label: "Возможно", reaction: "Скромность обнаружена. Система всё равно записала вас в именинники.", effect: { festive: 6, charisma: 3, cake: 4 } },
          { label: "Я вообще легенда", reaction: "Подозрительно уверенный ответ. Принят без дополнительных доказательств.", effect: { festive: 10, charisma: 8, cake: 0 } }
        ]
      },
      {
        title: "Готовность к поздравлениям",
        analysis: "Проверка устойчивости к добрым словам и внезапным объятиям...",
        prompt: "Подтвердите, что вы готовы принимать поздравления, комплименты и умеренно торжественные взгляды.",
        options: [
          { label: "Готов на 100%", reaction: "Отлично. Система любит людей, которые не спорят с хорошими новостями.", effect: { festive: 9, charisma: 4, cake: 1 } },
          { label: "Ладно, давайте", reaction: "Ваше мнение учтено и торжественно одобрено.", effect: { festive: 6, charisma: 2, cake: 1 } },
          { label: "Только если с тортом", reaction: "Условия приняты. Система уважает сильную переговорную позицию.", effect: { festive: 7, charisma: 3, cake: 8 } }
        ]
      },
      {
        title: "Отношение к торту",
        analysis: "Измерение уровня доверия к крему, коржам и праздничной вилке...",
        prompt: "Каково ваше официальное отношение к торту в этот исторически важный день?",
        options: [
          { label: "Торт обязателен", reaction: "Система одобряет торт. Наука тоже, но менее эмоционально.", effect: { festive: 8, charisma: 1, cake: 14 } },
          { label: "Главное, чтобы вкусно", reaction: "Разумный подход. Практичность красиво сочетается с праздником.", effect: { festive: 7, charisma: 2, cake: 8 } },
          { label: "Я сам и есть десерт настроения", reaction: "Ответ сильный. Чуть самоуверенный. Поэтому особенно хороший.", effect: { festive: 5, charisma: 10, cake: 4 } }
        ]
      },
      {
        title: "Ожидания от дня",
        analysis: "Прогнозирование уровня веселья и вероятности внезапного счастья...",
        prompt: "Что система должна ожидать от сегодняшнего дня в вашем исполнении?",
        options: [
          { label: "Максимум удовольствия", reaction: "Максимальный уровень амбиций. Система кивает с уважением.", effect: { festive: 11, charisma: 4, cake: 3 } },
          { label: "Спокойно, но красиво", reaction: "Элегантная стратегия. Праздничность без суеты тоже считается.", effect: { festive: 7, charisma: 5, cake: 2 } },
          { label: "Посмотрим по обстоятельствам", reaction: "Гибкость обнаружена. День одобряет такой стиль управления реальностью.", effect: { festive: 6, charisma: 3, cake: 1 } }
        ]
      },
      {
        title: "Проверка харизмы",
        analysis: "Система надевает воображаемые очки и оценивает общий уровень крутости...",
        prompt: "Оцените текущий уровень своей харизмы по внутренней очень честной шкале.",
        options: [
          { label: "Стабильно мощный", reaction: "Показатели уверенные. Приборы слегка покраснели от уважения.", effect: { festive: 4, charisma: 12, cake: 0 } },
          { label: "Сегодня особенно хорош", reaction: "Принято. Система любит, когда факты называются своими именами.", effect: { festive: 6, charisma: 10, cake: 1 } },
          { label: "Скромно, но опасно обаятельный", reaction: "Скрытая мощь зафиксирована. Это всегда выглядит солидно.", effect: { festive: 5, charisma: 9, cake: 2 } }
        ]
      },
      {
        title: "Финальное сканирование",
        analysis: "Финальный анализ характера, настроения и способности украшать собой сегодняшний день...",
        prompt: "Выберите финальную формулировку, с которой система официально допустит вас к празднованию.",
        options: [
          { label: "Статус: опасно хорош", reaction: "Вердикт смелый и, к сожалению для скромности, правдивый.", effect: { festive: 8, charisma: 7, cake: 2 } },
          { label: "Статус: нужен ещё один подарок", reaction: "Система не может спорить с настолько разумной юридической позицией.", effect: { festive: 9, charisma: 5, cake: 6 } },
          { label: "Статус: официально именинник", reaction: "Классика. Стильно, чисто, без лишнего шума. Система ценит.", effect: { festive: 7, charisma: 4, cake: 3 } }
        ]
      }
    ];

    const state = {
      currentStep: 0,
      metrics: { festive: 46, charisma: 52, cake: 61 },
      typingToken: 0,
      secretUnlocked: false,
      respectUsed: false
    };

    const elements = {
      shell: document.getElementById("shell"),
      bootScreen: document.getElementById("bootScreen"),
      dialogScreen: document.getElementById("dialogScreen"),
      finalScreen: document.getElementById("finalScreen"),
      bootLines: document.getElementById("bootLines"),
      bootProgress: document.getElementById("bootProgress"),
      statusPill: document.getElementById("statusPill"),
      stepText: document.getElementById("stepText"),
      promptText: document.getElementById("promptText"),
      reactionBox: document.getElementById("reactionBox"),
      reactionText: document.getElementById("reactionText"),
      choiceGrid: document.getElementById("choiceGrid"),
      stepIndicator: document.getElementById("stepIndicator"),
      analysisLine: document.getElementById("analysisLine"),
      festiveFill: document.getElementById("festiveFill"),
      charismaFill: document.getElementById("charismaFill"),
      cakeFill: document.getElementById("cakeFill"),
      festiveValue: document.getElementById("festiveValue"),
      charismaValue: document.getElementById("charismaValue"),
      cakeValue: document.getElementById("cakeValue"),
      panelTitle: document.getElementById("panelTitle"),
      finalTitle: document.getElementById("finalTitle"),
      finalCopy: document.getElementById("finalCopy"),
      summaryGrid: document.getElementById("summaryGrid"),
      respectButton: document.getElementById("respectButton"),
      restartButton: document.getElementById("restartButton"),
      respectMessage: document.getElementById("respectMessage"),
      finalNote: document.getElementById("finalNote"),
      finalAudio: document.getElementById("finalAudio"),
      toast: document.getElementById("toast"),
      clock: document.getElementById("clock"),
      canvas: document.getElementById("celebrationCanvas")
    };

    let isLocked = false;
    let toastTimer = null;
    let confettiPieces = [];
    let confettiFrame = null;
    let pendingSkipWait = null;
    const ctx = elements.canvas.getContext("2d");

    function clamp(value, min, max) {
      return Math.max(min, Math.min(max, value));
    }

    function delay(ms) {
      return new Promise((resolve) => setTimeout(resolve, ms));
    }

    function getReadingPause(text, mode = "reaction") {
      const length = text.replace(/\s+/g, " ").trim().length;

      if (mode === "boot") {
        return clamp(360 + length * 12, 420, 980);
      }

      return clamp(1200 + length * 16, 1500, 2800);
    }

    function cancelPendingSkipWait() {
      if (!pendingSkipWait) {
        return;
      }

      clearTimeout(pendingSkipWait.timerId);
      pendingSkipWait.node.removeEventListener("click", pendingSkipWait.onSkip);
      pendingSkipWait.node.classList.remove("skippable");
      pendingSkipWait.resolve();
      pendingSkipWait = null;
    }

    function waitForReadablePause(text, options = {}) {
      const {
        mode = "reaction",
        node = null,
        hint = ""
      } = options;

      cancelPendingSkipWait();

      const timeout = getReadingPause(text, mode);

      if (!node) {
        return delay(timeout);
      }

      return new Promise((resolve) => {
        const finish = () => {
          if (!pendingSkipWait) {
            resolve();
            return;
          }

          clearTimeout(pendingSkipWait.timerId);
          pendingSkipWait.node.removeEventListener("click", pendingSkipWait.onSkip);
          pendingSkipWait.node.classList.remove("skippable");
          pendingSkipWait = null;
          resolve();
        };

        const onSkip = () => finish();

        pendingSkipWait = {
          node,
          onSkip,
          timerId: setTimeout(finish, timeout),
          resolve
        };

        node.classList.add("skippable");
        node.addEventListener("click", onSkip);

        if (hint) {
          elements.analysisLine.textContent = hint;
        }
      });
    }

    function updateClock() {
      const now = new Date();
      elements.clock.textContent = now.toLocaleTimeString("ru-RU", { hour: "2-digit", minute: "2-digit" });
    }

    function resizeCanvas() {
      const ratio = window.devicePixelRatio || 1;
      elements.canvas.width = window.innerWidth * ratio;
      elements.canvas.height = window.innerHeight * ratio;
      elements.canvas.style.width = `${window.innerWidth}px`;
      elements.canvas.style.height = `${window.innerHeight}px`;
      ctx.setTransform(ratio, 0, 0, ratio, 0, 0);
    }

    function setMeters() {
      const { festive, charisma, cake } = state.metrics;
      elements.festiveFill.style.width = `${festive}%`;
      elements.charismaFill.style.width = `${charisma}%`;
      elements.cakeFill.style.width = `${cake}%`;
      elements.festiveValue.textContent = `${festive}%`;
      elements.charismaValue.textContent = `${charisma}%`;
      elements.cakeValue.textContent = `${cake}%`;
    }

    function updateIndicator() {
      elements.stepIndicator.innerHTML = "";
      steps.forEach((_, index) => {
        const dot = document.createElement("span");
        if (index < state.currentStep) {
          dot.classList.add("done");
        } else if (index === state.currentStep) {
          dot.classList.add("active");
        }
        elements.stepIndicator.appendChild(dot);
      });
    }

    function showToast(message) {
      elements.toast.textContent = message;
      elements.toast.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => elements.toast.classList.remove("show"), 2600);
    }

    async function typeText(node, text, speed = 24) {
      state.typingToken += 1;
      const token = state.typingToken;
      node.textContent = "";
      node.classList.add("typing");

      for (let index = 0; index < text.length; index += 1) {
        if (token !== state.typingToken) {
          return;
        }

        node.textContent += text[index];
        const char = text[index];
        let timeout = speed;

        if (char === "." || char === "!" || char === "?") {
          timeout = speed * 5;
        } else if (char === "," || char === ";") {
          timeout = speed * 3;
        } else if (char === " ") {
          timeout = speed * 0.7;
        }

        await delay(timeout);
      }

      if (token === state.typingToken) {
        node.classList.remove("typing");
      }
    }

    async function runBootSequence() {
      elements.bootLines.innerHTML = "";

      for (let index = 0; index < loadingLines.length; index += 1) {
        const line = document.createElement("div");
        line.className = "boot-line visible";
        elements.bootLines.appendChild(line);
        await typeText(line, loadingLines[index], 18);
        line.classList.add("done");
        elements.bootProgress.style.width = `${((index + 1) / loadingLines.length) * 100}%`;
        await waitForReadablePause(loadingLines[index], { mode: "boot" });
      }

      elements.statusPill.textContent = "Именинник обнаружен";
      elements.stepText.textContent = "Загрузка завершена";
      await delay(420);
      elements.bootScreen.classList.remove("active");
      elements.dialogScreen.classList.add("active");
      renderStep();
    }

    function renderChoices(step) {
      elements.choiceGrid.innerHTML = "";

      step.options.forEach((option, index) => {
        const button = document.createElement("button");
        button.type = "button";
        button.className = "choice";
        button.textContent = option.label;
        button.addEventListener("click", () => handleChoice(index));
        elements.choiceGrid.appendChild(button);
        requestAnimationFrame(() => {
          setTimeout(() => button.classList.add("visible"), 80 + index * 70);
        });
      });
    }

    async function renderStep() {
      cancelPendingSkipWait();
      isLocked = false;
      const step = steps[state.currentStep];
      updateIndicator();
      elements.statusPill.textContent = `Протокол ${String(state.currentStep + 1).padStart(2, "0")}`;
      elements.stepText.textContent = `Шаг ${state.currentStep + 1} из ${steps.length} · ${step.title}`;
      elements.analysisLine.textContent = step.analysis;
      elements.choiceGrid.innerHTML = "";
      elements.reactionText.textContent = "";
      elements.reactionBox.classList.remove("visible");
      elements.reactionBox.classList.remove("skippable");
      await typeText(elements.promptText, step.prompt, 20);
      renderChoices(step);
    }

    async function handleChoice(optionIndex) {
      if (isLocked) {
        return;
      }

      isLocked = true;
      const step = steps[state.currentStep];
      const option = step.options[optionIndex];
      const buttons = Array.from(elements.choiceGrid.querySelectorAll(".choice"));
      buttons.forEach((button, index) => {
        button.disabled = true;
        if (index === optionIndex) {
          button.classList.add("selected");
        }
      });

      state.metrics.festive = clamp(state.metrics.festive + option.effect.festive, 0, 100);
      state.metrics.charisma = clamp(state.metrics.charisma + option.effect.charisma, 0, 100);
      state.metrics.cake = clamp(state.metrics.cake + option.effect.cake, 0, 100);
      setMeters();

      elements.analysisLine.textContent = `Ответ принят: ${option.label}. Выполняется дополнительная проверка на подозрительную крутость...`;
      elements.reactionBox.classList.add("visible");
      await typeText(elements.reactionText, option.reaction, 18);
      const pause = getReadingPause(option.reaction);
      const seconds = (pause / 1000).toFixed(1).replace(".0", "");
      await waitForReadablePause(option.reaction, {
        node: elements.reactionBox,
        hint: `Можно спокойно дочитать ответ. Автопереход через ${seconds} c, либо просто тапните по реплике.`
      });

      state.currentStep += 1;
      if (state.currentStep < steps.length) {
        renderStep();
      } else {
        showFinal();
      }
    }

    function switchScreen(target) {
      [elements.bootScreen, elements.dialogScreen, elements.finalScreen].forEach((screen) => screen.classList.remove("active"));
      target.classList.add("active");
    }

    function buildSummaryCards() {
      const moodLabel = state.metrics.festive >= 82 ? "Праздник уже вас боится" : state.metrics.festive >= 68 ? "Уверенно сияете" : "Спокойно, но солидно";
      const charismaLabel = state.metrics.charisma >= 82 ? "Опасно хорош" : state.metrics.charisma >= 70 ? "Очень убедителен" : "Сдержанно впечатляет";
      const cakeLabel = state.metrics.cake >= 86 ? "Торту лучше сдаться" : state.metrics.cake >= 72 ? "Полное одобрение" : "Готовность достойная";
      const cards = [
        { label: "Праздничность", value: moodLabel },
        { label: "Харизма", value: charismaLabel },
        { label: "Тортовый допуск", value: cakeLabel }
      ];

      if (state.secretUnlocked) {
        cards[2] = { label: "Скрытый протокол", value: "Легендарность раскрыта" };
      }

      elements.summaryGrid.innerHTML = "";
      cards.forEach((card) => {
        const article = document.createElement("article");
        article.className = "summary-card";
        article.innerHTML = `<span>${card.label}</span><strong>${card.value}</strong>`;
        elements.summaryGrid.appendChild(article);
      });
    }

    function stopFinalSong() {
      if (!elements.finalAudio) {
        return;
      }

      elements.finalAudio.pause();
      elements.finalAudio.currentTime = 0;
    }

    async function playFinalSong() {
      if (!elements.finalAudio) {
        return;
      }

      try {
        elements.finalAudio.currentTime = 0;
        await elements.finalAudio.play();
      } catch (error) {
        elements.finalNote.textContent = "Музыка готова, но браузер ждёт ещё один тап. Можно скачать трек кнопкой ниже.";
      }
    }

    function showFinal() {
      switchScreen(elements.finalScreen);
      elements.shell.classList.add("finalized");
      elements.statusPill.textContent = "Празднование разрешено";
      elements.stepText.textContent = "Финальный вердикт";
      elements.finalTitle.textContent = "Поздравление доставлено";
      elements.finalCopy.textContent = "Максимка! С Днем рождения! 🎉🥳 Желаю, чтобы жизнь была как хороший праздник: стол ломился от вкусного 🍕🍰, кошелек — от денег 💸, телефон — от приятных сообщений 📱💬, а голова — только от классных идей 💡, а не от последствий веселья 😄🍾. Пусть удача ходит за тобой хвостиком 🍀, проблемы стесняются подходить 🙈, а настроение будет таким бодрым, будто ты каждый день находишь в кармане неожиданную пятитысячную 😁💵. Здоровья тебе богатырского 💪, юмора — неубиваемого 😂, и чтобы все твои планы сбывались быстрее, чем заканчивается салат на дне рождения! 🥗🔥 ";
      elements.finalNote.textContent = state.secretUnlocked
        ? "Секретный протокол тоже подтверждает: уровень легендарности тревожно высокий."
        : "Сегодня вам официально разрешено быть максимально довольным собой.";
      buildSummaryCards();
      launchConfetti(180);
      playFinalSong();
    }

    function resetState() {
      cancelPendingSkipWait();
      stopFinalSong();
      state.currentStep = 0;
      state.metrics = { festive: 46, charisma: 52, cake: 61 };
      state.typingToken += 1;
      state.respectUsed = false;
      elements.respectButton.disabled = false;
      elements.respectButton.textContent = "Нажать для уважения";
      elements.respectMessage.textContent = "";
      elements.respectMessage.classList.remove("visible");
      elements.shell.classList.remove("finalized");
      setMeters();
      switchScreen(elements.dialogScreen);
      renderStep();
    }

    function createPiece(originX, originY, spread = 240) {
      const colors = ["#38cfa6", "#ffcb69", "#ff8dc0", "#ffb891", "#ffffff"];
      const angle = Math.random() * Math.PI * 2;
      const velocity = 1.8 + Math.random() * 4.2;
      return {
        x: originX,
        y: originY,
        vx: Math.cos(angle) * velocity * (spread / 240),
        vy: Math.sin(angle) * velocity * 0.9 - (2 + Math.random() * 3.8),
        size: 4 + Math.random() * 6,
        color: colors[Math.floor(Math.random() * colors.length)],
        rotation: Math.random() * Math.PI * 2,
        spin: (Math.random() - 0.5) * 0.25,
        life: 80 + Math.random() * 40,
        gravity: 0.06 + Math.random() * 0.08
      };
    }

    function launchConfetti(amount = 120, burstX = window.innerWidth / 2, burstY = window.innerHeight * 0.28) {
      for (let index = 0; index < amount; index += 1) {
        confettiPieces.push(createPiece(burstX, burstY));
      }

      if (!confettiFrame) {
        animateConfetti();
      }
    }

    function animateConfetti() {
      ctx.clearRect(0, 0, window.innerWidth, window.innerHeight);
      confettiPieces = confettiPieces.filter((piece) => piece.life > 0 && piece.y < window.innerHeight + 40);

      confettiPieces.forEach((piece) => {
        piece.life -= 1;
        piece.x += piece.vx;
        piece.y += piece.vy;
        piece.vy += piece.gravity;
        piece.rotation += piece.spin;

        ctx.save();
        ctx.translate(piece.x, piece.y);
        ctx.rotate(piece.rotation);
        ctx.fillStyle = piece.color;
        ctx.globalAlpha = Math.max(piece.life / 110, 0);
        ctx.fillRect(-piece.size / 2, -piece.size / 2, piece.size, piece.size * 0.66);
        ctx.restore();
      });

      if (confettiPieces.length > 0) {
        confettiFrame = requestAnimationFrame(animateConfetti);
      } else {
        ctx.clearRect(0, 0, window.innerWidth, window.innerHeight);
        confettiFrame = null;
      }
    }

    function unlockSecret() {
      if (state.secretUnlocked) {
        showToast("Секретный протокол уже считает именинника слишком хорошим.");
        return;
      }

      state.secretUnlocked = true;
      state.metrics.festive = clamp(state.metrics.festive + 6, 0, 100);
      state.metrics.charisma = clamp(state.metrics.charisma + 8, 0, 100);
      setMeters();
      elements.shell.classList.add("secret");
      setTimeout(() => elements.shell.classList.remove("secret"), 700);
      if (elements.finalScreen.classList.contains("active")) {
        buildSummaryCards();
        elements.finalNote.textContent = "Секретный протокол тоже подтверждает: уровень легендарности тревожно высокий.";
      }
      showToast("Секретный протокол активирован: уровень легендарности увеличен.");
      launchConfetti(44, window.innerWidth / 2, 120);
    }

    elements.panelTitle.addEventListener("dblclick", unlockSecret);

    elements.respectButton.addEventListener("click", () => {
      if (state.respectUsed) {
        return;
      }

      state.respectUsed = true;
      elements.respectButton.disabled = true;
      elements.respectButton.textContent = "Уважение засчитано";
      elements.respectMessage.textContent = "Система приняла уважение. Дополнительный бонус: сегодня вам разрешено выглядеть так, будто вы всё это и планировали.";
      elements.respectMessage.classList.add("visible");
      launchConfetti(90, window.innerWidth / 2, window.innerHeight * 0.42);
    });

    elements.restartButton.addEventListener("click", resetState);
    window.addEventListener("resize", resizeCanvas);

    updateClock();
    resizeCanvas();
    setMeters();
    setInterval(updateClock, 1000);
    runBootSequence();
  </script>
</body>
</html>
