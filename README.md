<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mohammed Ayaan — Developer Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Geist:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --stage: #0e0904;
      --hi: #f7e6c4;
      --gold: #e7bd64;
      --deep: #a56e36;
      --text: #f5f4f7;
      --muted: rgba(245, 244, 247, 0.62);
      --u: min(calc(100vw / 1440), calc(100vh / 900));
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      background-color: var(--stage);
      color: var(--text);
      font-family: "Geist", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      overflow-x: hidden;
    }

    /* Scroll track: 18 story-units * 0.22 * 100vh + 100vh */
    #track {
      width: 100%;
      height: calc(18 * 0.22 * 100vh + 100vh);
      pointer-events: none;
    }

    /* Fixed Stage */
    #stage {
      position: fixed;
      inset: 0;
      overflow: hidden;
      background: var(--stage);
    }

    #gl {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
    }

    /* Nav */
    .nav {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: calc(92 * var(--u));
      z-index: 40;
      display: flex;
      align-items: center;
      padding: 0 calc(71 * var(--u));
      opacity: 0;
      will-change: opacity;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: calc(11 * var(--u));
      text-decoration: none;
      color: var(--text);
      font-size: calc(17 * var(--u));
      font-weight: 500;
      letter-spacing: -0.015em;
    }

    .brand svg {
      width: calc(24 * var(--u));
      height: calc(20 * var(--u));
      display: block;
    }

    .nav-links {
      position: absolute;
      left: calc(615 * var(--u));
      display: flex;
      align-items: center;
      gap: calc(34 * var(--u));
    }

    .nav-links a {
      color: rgba(245, 244, 247, 0.88);
      text-decoration: none;
      font-size: calc(11.5 * var(--u));
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.09em;
      transition: color 0.2s ease;
      white-space: nowrap;
      cursor: pointer;
    }

    .nav-links a:hover {
      color: var(--gold);
    }

    .nav-cta {
      margin-left: auto;
      background: rgba(40, 36, 32, 0.82);
      border: 1px solid rgba(245, 244, 247, 0.14);
      color: var(--text);
      font-family: inherit;
      font-size: calc(11.5 * var(--u));
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.09em;
      padding: calc(12 * var(--u)) calc(22 * var(--u));
      border-radius: 999px;
      cursor: pointer;
      backdrop-filter: blur(8px);
      transition: background 0.2s ease, border-color 0.2s ease;
    }

    .nav-cta:hover {
      background: rgba(60, 52, 44, 0.92);
      border-color: rgba(231, 189, 100, 0.45);
    }

    .nav-right {
      margin-left: auto;
      display: flex;
      align-items: center;
      gap: 12px;
      flex-shrink: 0;
      position: relative;
      z-index: 50;
    }

    .nav-right .nav-cta {
      margin-left: 0;
    }

    .social-icon-btn {
      width: 36px;
      height: 36px;
      min-width: 36px;
      min-height: 36px;
      border-radius: 50%;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background: rgba(40, 36, 32, 0.85);
      border: 1px solid rgba(231, 189, 100, 0.45);
      color: #f7e6c4;
      text-decoration: none;
      backdrop-filter: blur(8px);
      opacity: 1 !important;
      visibility: visible !important;
      flex-shrink: 0;
      transition: all 0.25s ease;
    }

    .social-icon-btn svg {
      width: 18px;
      height: 18px;
      display: block;
      flex-shrink: 0;
    }

    .social-icon-btn:hover {
      background: rgba(231, 189, 100, 0.2);
      border-color: #e7bd64;
      transform: translateY(-1px);
    }

    /* Typography Blocks */
    .story-block {
      position: absolute;
      z-index: 20;
      pointer-events: none;
      will-change: transform, opacity;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: calc(10 * var(--u));
      font-size: calc(11.5 * var(--u));
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.24em;
      color: var(--text);
      margin-bottom: calc(18 * var(--u));
    }

    .eyebrow-icon {
      width: calc(14 * var(--u));
      height: calc(14 * var(--u));
      flex-shrink: 0;
    }

    .heading {
      font-weight: 400;
      letter-spacing: -0.022em;
      line-height: 1.1;
      color: var(--text);
    }

    .copy {
      font-weight: 400;
      font-size: calc(15.5 * var(--u));
      line-height: 1.56;
      color: var(--muted);
      margin-top: calc(18 * var(--u));
      max-width: calc(460 * var(--u));
    }

    .scram-dim {
      opacity: 0.45;
    }

    /* Hero */
    #hero {
      left: calc(71 * var(--u));
      top: 50%;
      transform: translateY(calc(-185 * var(--u)));
      max-width: calc(580 * var(--u));
      pointer-events: auto;
    }

    #hero h1 {
      font-size: calc(50 * var(--u));
    }

    #hero .copy {
      opacity: 0;
    }

    .hero-actions {
      display: flex;
      align-items: center;
      gap: calc(14 * var(--u));
      margin-top: calc(30 * var(--u));
      flex-wrap: wrap;
    }

    .btn-white {
      display: inline-flex;
      align-items: center;
      gap: calc(12 * var(--u));
      background: #f5f4f7;
      color: #120e0a;
      border: none;
      border-radius: 999px;
      padding: calc(7 * var(--u)) calc(7 * var(--u)) calc(7 * var(--u)) calc(22 * var(--u));
      font-family: inherit;
      font-size: calc(11.5 * var(--u));
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.09em;
      cursor: pointer;
      clip-path: inset(0 100% 0 0 round 999px);
      will-change: clip-path;
      transition: transform 0.2s ease, background 0.2s ease;
    }

    .btn-white:hover {
      background: #ffffff;
      transform: translateY(-1px);
    }

    .btn-plus {
      width: calc(32 * var(--u));
      height: calc(32 * var(--u));
      border-radius: 50%;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at 35% 30%, #f7e6c4 0%, #e7bd64 48%, #a56e36 100%);
      color: #140e07;
      font-size: calc(17 * var(--u));
      font-weight: 400;
      line-height: 1;
    }

    .btn-dark {
      background: rgba(40, 36, 32, 0.82);
      color: var(--text);
      border: 1px solid rgba(245, 244, 247, 0.14);
      border-radius: 999px;
      padding: calc(14.5 * var(--u)) calc(24 * var(--u));
      font-family: inherit;
      font-size: calc(11.5 * var(--u));
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.09em;
      cursor: pointer;
      opacity: 0;
      backdrop-filter: blur(8px);
      transition: background 0.2s ease, border-color 0.2s ease;
    }

    .btn-dark:hover {
      background: rgba(62, 54, 46, 0.92);
      border-color: rgba(231, 189, 100, 0.42);
    }

    /* Section B — About */
    #secB {
      left: calc(71 * var(--u));
      top: 50%;
      transform: translateY(calc(66 * var(--u)));
      max-width: calc(540 * var(--u));
      opacity: 0;
    }

    #secB h2 {
      font-size: calc(38 * var(--u));
    }

    #secB .copy {
      opacity: 0;
    }

    /* Section C — The Craft */
    #secC {
      left: 50%;
      top: 50%;
      transform: translate(-50%, calc(168 * var(--u)));
      text-align: center;
      width: calc(680 * var(--u));
      max-width: 92vw;
      opacity: 0;
    }

    #secC h2 {
      font-size: calc(34 * var(--u));
    }

    /* Responsive: Portrait / Narrow */
    @media (max-width: 820px), (max-aspect-ratio: 1/1) {
      :root {
        --u: calc(100vw / 430);
      }
      .nav {
        padding: 0 22px;
      }
      .nav-links {
        display: none;
      }
      #hero {
        left: 22px;
        right: 22px;
        top: auto;
        bottom: 12vh;
        transform: none;
        max-width: none;
      }
      #hero h1 {
        font-size: clamp(32px, 8.5vw, 44px);
      }
      #secB {
        left: 22px;
        right: 22px;
        top: auto;
        bottom: 12vh;
        transform: none;
        max-width: none;
      }
      #secB h2 {
        font-size: clamp(26px, 7vw, 36px);
      }
      #secC {
        left: 22px;
        right: 22px;
        top: auto;
        bottom: 12vh;
        width: auto;
        max-width: none;
        transform: none;
      }
      #secC h2 {
        font-size: clamp(24px, 6.5vw, 32px);
      }
    }

    /* Portfolio Command Dashboard */
    #dashWrap {
      position: fixed;
      inset: 0;
      z-index: 30;
      display: flex;
      align-items: center;
      justify-content: center;
      perspective: calc(1400 * var(--u));
      pointer-events: none;
      opacity: 0;
      will-change: opacity;
    }

    #dash {
      width: calc(1262 * var(--u));
      max-width: 94vw;
      height: calc(560 * var(--u));
      max-height: 82vh;
      background: #151210;
      border: 1px solid rgba(231, 189, 100, 0.16);
      border-radius: calc(16 * var(--u));
      box-shadow: 0 calc(40 * var(--u)) calc(120 * var(--u)) rgba(0, 0, 0, 0.72),
                  0 0 calc(60 * var(--u)) rgba(231, 189, 100, 0.08);
      display: grid;
      grid-template-columns: calc(226 * var(--u)) 1fr;
      overflow: hidden;
      transform-origin: top center;
      transform: translateY(62vh) rotateX(48deg);
      will-change: transform;
      pointer-events: none;
    }

    #dash.is-interactive {
      pointer-events: auto;
    }

    .dash-side {
      background: rgba(14, 11, 9, 0.78);
      border-right: 1px solid rgba(245, 244, 247, 0.07);
      padding: calc(24 * var(--u)) calc(16 * var(--u));
      display: flex;
      flex-direction: column;
      gap: calc(24 * var(--u));
    }

    .dash-brand {
      display: flex;
      align-items: center;
      gap: calc(10 * var(--u));
      padding: 0 calc(10 * var(--u));
      color: var(--text);
      font-size: calc(15 * var(--u));
      font-weight: 500;
      letter-spacing: -0.015em;
    }

    .dash-brand svg {
      width: calc(22 * var(--u));
      height: calc(18 * var(--u));
      flex-shrink: 0;
    }

    .dash-nav {
      display: flex;
      flex-direction: column;
      gap: calc(6 * var(--u));
    }

    .dash-tab {
      width: 100%;
      text-align: left;
      background: transparent;
      border: none;
      color: var(--muted);
      font-family: inherit;
      font-size: calc(13.5 * var(--u));
      font-weight: 500;
      padding: calc(12 * var(--u)) calc(16 * var(--u));
      border-radius: calc(10 * var(--u));
      cursor: pointer;
      transition: color 0.2s ease, background 0.2s ease;
    }

    .dash-tab:hover {
      color: var(--text);
      background: rgba(245, 244, 247, 0.04);
    }

    .dash-tab.active {
      background: linear-gradient(135deg, #f4d898 0%, #e7bd64 45%, #a56e36 100%);
      color: #140e07;
      font-weight: 600;
    }

    .dash-main {
      padding: calc(28 * var(--u)) calc(32 * var(--u));
      display: flex;
      flex-direction: column;
      gap: calc(20 * var(--u));
      overflow-y: auto;
    }

    .dash-panel {
      display: none;
      flex-direction: column;
      gap: calc(18 * var(--u));
      height: 100%;
    }

    .dash-panel.active {
      display: flex;
    }

    .dash-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: calc(16 * var(--u));
    }

    .dash-title {
      font-size: calc(22 * var(--u));
      font-weight: 500;
      letter-spacing: -0.02em;
      color: var(--text);
    }

    .dash-chips {
      display: flex;
      align-items: center;
      gap: calc(8 * var(--u));
    }

    .dash-chip {
      font-size: calc(11.5 * var(--u));
      font-weight: 500;
      color: var(--hi);
      background: rgba(231, 189, 100, 0.12);
      border: 1px solid rgba(231, 189, 100, 0.32);
      padding: calc(6 * var(--u)) calc(14 * var(--u));
      border-radius: 999px;
      white-space: nowrap;
    }

    .kpi-row {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: calc(12 * var(--u));
    }

    .kpi-card {
      background: rgba(255, 255, 255, 0.025);
      border: 1px solid rgba(245, 244, 247, 0.07);
      border-radius: calc(12 * var(--u));
      padding: calc(14 * var(--u)) calc(16 * var(--u));
    }

    .kpi-label {
      font-size: calc(11 * var(--u));
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--muted);
      margin-bottom: calc(6 * var(--u));
    }

    .kpi-val {
      font-size: calc(16 * var(--u));
      font-weight: 500;
      color: var(--text);
    }

    .avail-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(231, 189, 100, 0.06);
      border: 1px solid rgba(231, 189, 100, 0.18);
      border-radius: calc(10 * var(--u));
      padding: calc(12 * var(--u)) calc(18 * var(--u));
      font-size: calc(13.5 * var(--u));
    }

    .avail-link {
      background: none;
      border: none;
      color: var(--gold);
      font-family: inherit;
      font-size: calc(13 * var(--u));
      font-weight: 500;
      cursor: pointer;
    }

    .ov-grid {
      display: grid;
      grid-template-columns: 1.25fr 1fr;
      gap: calc(14 * var(--u));
    }

    .dash-card {
      background: rgba(255, 255, 255, 0.02);
      border: 1px solid rgba(245, 244, 247, 0.07);
      border-radius: calc(12 * var(--u));
      padding: calc(18 * var(--u)) calc(20 * var(--u));
      display: flex;
      flex-direction: column;
      gap: calc(12 * var(--u));
    }

    .dash-card h3 {
      font-size: calc(14.5 * var(--u));
      font-weight: 500;
      color: var(--text);
    }

    .skill-bars {
      display: flex;
      flex-direction: column;
      gap: calc(10 * var(--u));
    }

    .sbar-row {
      display: grid;
      grid-template-columns: calc(140 * var(--u)) 1fr auto;
      align-items: center;
      gap: calc(10 * var(--u));
      font-size: calc(12 * var(--u));
    }

    .sbar-name {
      color: var(--text);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .sbar-track {
      height: calc(10 * var(--u));
      background: rgba(245, 244, 247, 0.06);
      border-radius: 999px;
      overflow: hidden;
    }

    .sbar-fill {
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, #a56e36 0%, #e7bd64 65%, #f7e6c4 100%);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.35);
    }

    .sbar-tag {
      color: var(--gold);
      font-size: calc(11 * var(--u));
      white-space: nowrap;
    }

    .update-item {
      border-left: 2px solid var(--gold);
      padding-left: calc(12 * var(--u));
    }

    .update-item strong {
      display: block;
      font-size: calc(13 * var(--u));
      font-weight: 500;
      color: var(--text);
      margin-bottom: calc(2 * var(--u));
    }

    .update-item p {
      font-size: calc(12 * var(--u));
      color: var(--muted);
      line-height: 1.45;
    }

    .tiles-row {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: calc(12 * var(--u));
    }

    .stack-tile {
      background: rgba(255, 255, 255, 0.025);
      border: 1px solid rgba(245, 244, 247, 0.07);
      border-radius: calc(10 * var(--u));
      padding: calc(12 * var(--u)) calc(14 * var(--u));
      cursor: pointer;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .stack-tile:hover {
      border-color: rgba(231, 189, 100, 0.4);
      transform: translateY(-2px);
    }

    .stack-tile strong {
      display: block;
      font-size: calc(13 * var(--u));
      font-weight: 500;
      color: var(--text);
      margin-bottom: calc(4 * var(--u));
    }

    .stack-tile span {
      font-size: calc(11.5 * var(--u));
      color: var(--muted);
    }

    .skills-grid, .projects-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: calc(14 * var(--u));
    }

    .proj-card {
      background: rgba(255, 255, 255, 0.025);
      border: 1px solid rgba(245, 244, 247, 0.08);
      border-radius: calc(12 * var(--u));
      padding: calc(18 * var(--u));
      display: flex;
      flex-direction: column;
      gap: calc(8 * var(--u));
    }

    .proj-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .proj-card h4 {
      font-size: calc(15 * var(--u));
      font-weight: 500;
      color: var(--text);
    }

    .proj-card p {
      font-size: calc(12.5 * var(--u));
      color: var(--muted);
      line-height: 1.5;
    }

    .proj-links {
      display: flex;
      gap: calc(14 * var(--u));
      margin-top: calc(4 * var(--u));
      font-size: calc(12 * var(--u));
    }

    .proj-links a, .contact-link {
      color: var(--gold);
      text-decoration: none;
      font-size: calc(13 * var(--u));
    }

    .proj-links a:hover, .contact-link:hover {
      text-decoration: underline;
    }

    .timeline {
      display: flex;
      flex-direction: column;
      gap: calc(14 * var(--u));
      border-left: 1px solid rgba(231, 189, 100, 0.35);
      padding-left: calc(20 * var(--u));
      margin-left: calc(8 * var(--u));
    }

    .tl-item {
      position: relative;
    }

    .tl-item::before {
      content: "";
      position: absolute;
      left: calc(-25 * var(--u));
      top: calc(5 * var(--u));
      width: calc(9 * var(--u));
      height: calc(9 * var(--u));
      border-radius: 50%;
      background: var(--gold);
      box-shadow: 0 0 10px rgba(231, 189, 100, 0.65);
    }

    .tl-item strong {
      display: block;
      font-size: calc(14 * var(--u));
      color: var(--text);
      margin-bottom: calc(2 * var(--u));
    }

    .tl-item span {
      font-size: calc(12.5 * var(--u));
      color: var(--muted);
    }

    /* Contact Tab */
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: calc(18 * var(--u));
      flex: 1;
    }

    .contact-links {
      display: flex;
      flex-direction: column;
      gap: calc(12 * var(--u));
      margin-top: calc(10 * var(--u));
    }

    .contact-row {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: calc(10 * var(--u)) calc(14 * var(--u));
      border-radius: calc(10 * var(--u));
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(231, 189, 100, 0.22);
      color: #f7e6c4;
      text-decoration: none;
      font-size: calc(13 * var(--u));
      font-weight: 500;
      opacity: 1;
      visibility: visible;
      transition: border-color 0.2s ease, background 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease;
    }

    .contact-row svg {
      width: 18px;
      height: 18px;
      min-width: 18px;
      min-height: 18px;
      display: block;
      color: #f7e6c4;
      flex-shrink: 0;
    }

    .contact-row span {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .contact-row:hover {
      border-color: rgba(231, 189, 100, 0.65);
      background: rgba(231, 189, 100, 0.1);
      box-shadow: 0 0 calc(18 * var(--u)) rgba(231, 189, 100, 0.22);
      transform: translateY(-1px);
    }

    .contact-form {
      display: flex;
      flex-direction: column;
      gap: calc(12 * var(--u));
    }

    .cf-input, .cf-textarea {
      width: 100%;
      background: rgba(255, 255, 255, 0.045);
      border: 1px solid rgba(245, 244, 247, 0.14);
      border-radius: calc(8 * var(--u));
      padding: calc(11 * var(--u)) calc(14 * var(--u));
      color: var(--text);
      font-family: inherit;
      font-size: calc(13 * var(--u));
      outline: none;
      transition: border-color 0.2s ease;
    }

    .cf-input:focus, .cf-textarea:focus {
      border-color: var(--gold);
    }

    .cf-textarea {
      min-height: calc(118 * var(--u));
      resize: vertical;
    }

    .cf-submit {
      align-self: flex-start;
      background: linear-gradient(135deg, #f7e6c4 0%, #e7bd64 50%, #c8913f 100%);
      color: #140e07;
      border: none;
      border-radius: 999px;
      padding: calc(12 * var(--u)) calc(26 * var(--u));
      font-family: inherit;
      font-size: calc(12 * var(--u));
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      cursor: pointer;
      transition: transform 0.2s ease, opacity 0.2s ease;
    }

    .cf-submit:hover {
      transform: translateY(-1px);
      opacity: 0.94;
    }

    .cf-status {
      font-size: calc(12 * var(--u));
      min-height: calc(16 * var(--u));
      color: var(--gold);
    }

    @media (max-width: 820px), (max-aspect-ratio: 1/1) {
      #dash {
        grid-template-columns: 1fr;
        height: auto;
        max-height: 80vh;
        overflow-y: auto;
      }
      .dash-side {
        border-right: none;
        border-bottom: 1px solid rgba(245, 244, 247, 0.08);
        padding: 14px;
        gap: 12px;
      }
      .dash-nav {
        flex-direction: row;
        overflow-x: auto;
        gap: 6px;
      }
      .dash-tab {
        width: auto;
        white-space: nowrap;
        padding: 8px 14px;
        font-size: 12px;
      }
      .dash-main {
        padding: 16px;
      }
      .kpi-row, .tiles-row {
        grid-template-columns: repeat(2, 1fr);
      }
      .ov-grid, .skills-grid, .projects-grid, .contact-grid {
        grid-template-columns: 1fr;
      }
      .dash-chips {
        display: none;
      }
    }
  </style>
</head>
<body>
  <div id="track"></div>

  <div id="stage">
    <canvas id="gl"></canvas>

    <!-- Nav -->
    <nav class="nav" id="nav">
      <a href="#" class="brand" data-scroll="0" aria-label="Mohammed Ayaan Home">
        <svg viewBox="0 0 24 20" fill="none" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="ambrelGrad" x1="0" y1="0" x2="24" y2="20" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#f4d898" />
              <stop offset="100%" stop-color="#c8913f" />
            </linearGradient>
          </defs>
          <path d="M5 1L9.2 1L5.2 19H1L5 1Z" fill="url(#ambrelGrad)" />
          <path d="M12.4 1H16.6L12.6 19H8.4L12.4 1Z" fill="url(#ambrelGrad)" opacity="0.86" />
          <path d="M19.8 1H24L20 19H15.8L19.8 1Z" fill="url(#ambrelGrad)" opacity="0.72" />
        </svg>
        <span>Mohammed Ayaan</span>
      </a>

      <div class="nav-links">
        <a data-scroll="0">Home</a>
        <a data-scroll="3.0">About</a>
        <a data-scroll="10.5">Skills</a>
        <a data-scroll="18.0">Contact</a>
      </div>

      <div class="nav-right">
        <a class="social-icon-btn" href="https://github.com/mohammedayaan9043-creator" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" style="display:block;width:18px;height:18px;flex-shrink:0;" aria-hidden="true">
            <path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
          </svg>
        </a>
        <a class="social-icon-btn" href="https://www.linkedin.com/in/mohammad-ayaan-undefined-5020ab386?utm_source=share_via&utm_content=profile&utm_medium=member_android" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" style="display:block;width:18px;height:18px;flex-shrink:0;" aria-hidden="true">
            <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z" />
          </svg>
        </a>
        <button class="nav-cta" type="button" data-scroll="18.0">Let's Talk</button>
      </div>
    </nav>

    <!-- Hero -->
    <section class="story-block" id="hero">
      <div class="eyebrow">
        <svg class="eyebrow-icon" viewBox="0 0 14 14" fill="none">
          <circle cx="7" cy="7" r="5.5" stroke="#e7bd64" stroke-width="1.5" />
          <circle cx="7" cy="7" r="1.6" fill="#f7e6c4" />
        </svg>
        <span id="heroEye">DEVELOPER · BUILDER · DESIGNER</span>
      </div>
      <h1 class="heading">
        <span id="heroL1">Mohammed</span><br />
        <span id="heroL2">Ayaan</span>
      </h1>
      <p class="copy" id="heroCopy">
        Building Flutter apps, automating workflows with n8n, designing clean interfaces, and exploring AI-assisted full-stack development.
      </p>
      <div class="hero-actions">
        <button class="btn-white" id="heroBtn1" type="button" data-scroll="18.0">
          <span>View Portfolio</span>
          <span class="btn-plus">+</span>
        </button>
        <button class="btn-dark" id="heroBtn2" type="button" data-scroll="18.0">Contact Me</button>
      </div>
    </section>

    <!-- Section B — About -->
    <section class="story-block" id="secB">
      <div class="eyebrow">
        <svg class="eyebrow-icon" viewBox="0 0 14 14" fill="none">
          <circle cx="7" cy="7" r="5.5" stroke="#e7bd64" stroke-width="1.5" />
          <circle cx="7" cy="7" r="1.6" fill="#f7e6c4" />
        </svg>
        <span id="secBEye">ABOUT &amp; APPROACH</span>
      </div>
      <h2 class="heading">
        <span id="secBL1">One Builder.</span><br />
        <span id="secBL2">Practical Digital Products.</span>
      </h2>
      <p class="copy" id="secBCopy">
        I combine Flutter app development, n8n automation, Python basics, and UI/UX design—using AI-assisted coding to turn concepts into working prototypes while upskilling in Docker.
      </p>
    </section>

    <!-- Section C — The Craft -->
    <section class="story-block" id="secC">
      <div class="eyebrow">
        <svg class="eyebrow-icon" viewBox="0 0 14 14" fill="none">
          <circle cx="7" cy="7" r="5.5" stroke="#e7bd64" stroke-width="1.5" />
          <circle cx="7" cy="7" r="1.6" fill="#f7e6c4" />
        </svg>
        <span id="secCEye">SKILLSET &amp; STACK</span>
      </div>
      <h2 class="heading">
        <span id="secCL1">Learning. Building.</span><br />
        <span id="secCL2">Shipping Every Day.</span>
      </h2>
    </section>

    <!-- Portfolio Command Dashboard -->
    <div id="dashWrap">
      <div id="dash" role="region" aria-label="Portfolio Command Dashboard">
        <aside class="dash-side">
          <div class="dash-brand">
            <svg viewBox="0 0 24 20" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M5 1L9.2 1L5.2 19H1L5 1Z" fill="url(#ambrelGrad)" />
              <path d="M12.4 1H16.6L12.6 19H8.4L12.4 1Z" fill="url(#ambrelGrad)" opacity="0.86" />
              <path d="M19.8 1H24L20 19H15.8L19.8 1Z" fill="url(#ambrelGrad)" opacity="0.72" />
            </svg>
            <span>Mohammed Ayaan</span>
          </div>
          <nav class="dash-nav" aria-label="Dashboard sections">
            <button class="dash-tab active" type="button" data-tab="overview">Overview</button>
            <button class="dash-tab" type="button" data-tab="skills">Skills</button>
            <button class="dash-tab" type="button" data-tab="projects">Projects</button>
            <button class="dash-tab" type="button" data-tab="journey">Journey</button>
            <button class="dash-tab" type="button" data-tab="contact">Contact</button>
          </nav>
        </aside>

        <div class="dash-main">
          <!-- Overview Tab -->
          <div class="dash-panel active" id="panel-overview">
            <div class="dash-header">
              <h3 class="dash-title">Developer Overview</h3>
              <div class="dash-chips">
                <span class="dash-chip">Hands-on</span>
                <span class="dash-chip">Open to Collab</span>
              </div>
            </div>
            <div class="kpi-row">
              <div class="kpi-card">
                <div class="kpi-label">Focus</div>
                <div class="kpi-val">Flutter Apps</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-label">Automation</div>
                <div class="kpi-val">n8n Workflows</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-label">Stack</div>
                <div class="kpi-val">Python + AI-FS</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-label">Upskilling</div>
                <div class="kpi-val">Docker</div>
              </div>
            </div>
            <div class="avail-bar">
              <span>Currently building &amp; learning new technologies</span>
              <button class="avail-link" type="button" data-goto-tab="contact">Get in Touch &rarr;</button>
            </div>
            <div class="ov-grid">
              <div class="dash-card">
                <h3>Skill Focus Areas</h3>
                <div class="skill-bars">
                  <div class="sbar-row">
                    <span class="sbar-name">Flutter Apps</span>
                    <div class="sbar-track"><div class="sbar-fill" style="width: 86%"></div></div>
                    <span class="sbar-tag">Building</span>
                  </div>
                  <div class="sbar-row">
                    <span class="sbar-name">UI/UX Design</span>
                    <div class="sbar-track"><div class="sbar-fill" style="width: 68%"></div></div>
                    <span class="sbar-tag">Designing</span>
                  </div>
                  <div class="sbar-row">
                    <span class="sbar-name">n8n Automation</span>
                    <div class="sbar-track"><div class="sbar-fill" style="width: 54%"></div></div>
                    <span class="sbar-tag">Working</span>
                  </div>
                  <div class="sbar-row">
                    <span class="sbar-name">Python &amp; AI-FS</span>
                    <div class="sbar-track"><div class="sbar-fill" style="width: 38%"></div></div>
                    <span class="sbar-tag">Familiar</span>
                  </div>
                  <div class="sbar-row">
                    <span class="sbar-name">Docker</span>
                    <div class="sbar-track"><div class="sbar-fill" style="width: 24%"></div></div>
                    <span class="sbar-tag">Upskilling</span>
                  </div>
                </div>
              </div>
              <div class="dash-card">
                <h3>Latest Updates</h3>
                <div class="update-item">
                  <strong>Upskilling in Docker</strong>
                  <p>Learning container fundamentals and portable development environments.</p>
                </div>
                <div class="update-item">
                  <strong>Exploring AI-Assisted Full-Stack</strong>
                  <p>Shipping practical prototypes faster with modern tools and clean UI.</p>
                </div>
              </div>
            </div>
            <div class="tiles-row">
              <div class="stack-tile" data-goto-tab="projects">
                <strong>Flutter App</strong>
                <span>Cross-platform mobile UI</span>
              </div>
              <div class="stack-tile" data-goto-tab="projects">
                <strong>n8n Workflow</strong>
                <span>API &amp; task automation</span>
              </div>
              <div class="stack-tile" data-goto-tab="projects">
                <strong>UI/UX Case Study</strong>
                <span>Layouts &amp; design systems</span>
              </div>
              <div class="stack-tile" data-goto-tab="projects">
                <strong>Full-Stack / Python</strong>
                <span>AI-built prototypes</span>
              </div>
            </div>
          </div>

          <!-- Skills Tab -->
          <div class="dash-panel" id="panel-skills">
            <div class="dash-header">
              <h3 class="dash-title">Honest Skill Breakdown</h3>
              <div class="dash-chips"><span class="dash-chip">Always Improving</span></div>
            </div>
            <div class="skills-grid">
              <div class="proj-card">
                <div class="proj-top"><h4>Flutter Application Dev</h4><span class="sbar-tag">Building</span></div>
                <p>Building cross-platform mobile applications with clean Flutter UI and structured widgets.</p>
              </div>
              <div class="proj-card">
                <div class="proj-top"><h4>UI/UX Design</h4><span class="sbar-tag">Designing</span></div>
                <p>Crafting modern interfaces with attention to layout, usability, and visual hierarchy.</p>
              </div>
              <div class="proj-card">
                <div class="proj-top"><h4>n8n Workflow Automation</h4><span class="sbar-tag">Working</span></div>
                <p>Connecting services, automating repetitive tasks, and exploring AI-powered workflows.</p>
              </div>
              <div class="proj-card">
                <div class="proj-top"><h4>Python &amp; Full-Stack Vibe Coding</h4><span class="sbar-tag">Familiar / Basic</span></div>
                <p>Familiar with Python fundamentals and using AI-assisted coding tools for full-stack prototypes.</p>
              </div>
              <div class="proj-card">
                <div class="proj-top"><h4>Docker</h4><span class="sbar-tag">Upskilling</span></div>
                <p>Learning container basics to package and run portable development environments.</p>
              </div>
            </div>
          </div>

          <!-- Projects Tab -->
          <div class="dash-panel" id="panel-projects">
            <div class="dash-header">
              <h3 class="dash-title">Things I've Been Building</h3>
              <div class="dash-chips"><span class="dash-chip">Portfolio Placeholders</span></div>
            </div>
            <div class="projects-grid">
              <div class="proj-card">
                <div class="proj-top"><h4>Flutter Mobile App</h4><span class="sbar-tag">In Progress</span></div>
                <p>Cross-platform mobile application focused on responsive UI and smooth navigation.</p>
                <div class="proj-links"><a href="#">GitHub &rarr;</a><a href="#">Live Demo &rarr;</a></div>
              </div>
              <div class="proj-card">
                <div class="proj-top"><h4>n8n Automation Workflow</h4><span class="sbar-tag">Prototype</span></div>
                <p>Automated workflow connecting external APIs and reducing manual repetitive tasks.</p>
                <div class="proj-links"><a href="#">Workflow Spec &rarr;</a></div>
              </div>
              <div class="proj-card">
                <div class="proj-top"><h4>UI/UX Design Concept</h4><span class="sbar-tag">Design</span></div>
                <p>Modern interface exploration focusing on typography, dark themes, and clarity.</p>
                <div class="proj-links"><a href="#">Case Study &rarr;</a></div>
              </div>
              <div class="proj-card">
                <div class="proj-top"><h4>AI-Assisted Full-Stack / Python</h4><span class="sbar-tag">Learning</span></div>
                <p>Practical web prototype combining basic Python scripting with modern frontend tools.</p>
                <div class="proj-links"><a href="#">GitHub &rarr;</a></div>
              </div>
            </div>
          </div>

          <!-- Journey Tab -->
          <div class="dash-panel" id="panel-journey">
            <div class="dash-header">
              <h3 class="dash-title">Learning. Building. Evolving.</h3>
            </div>
            <div class="timeline">
              <div class="tl-item">
                <strong>Programming Fundamentals &amp; Python</strong>
                <span>Started with core programming logic and familiarizing with Python scripting.</span>
              </div>
              <div class="tl-item">
                <strong>Flutter App Development</strong>
                <span>Moved into building cross-platform mobile apps and structured UI layouts.</span>
              </div>
              <div class="tl-item">
                <strong>UI/UX Design Exploration</strong>
                <span>Focused on usability, visual polish, and modern dark-mode design systems.</span>
              </div>
              <div class="tl-item">
                <strong>n8n Automation &amp; AI-Assisted Full-Stack</strong>
                <span>Connecting services with n8n and rapidly prototyping apps with AI coding workflows.</span>
              </div>
              <div class="tl-item">
                <strong>Upskilling in Docker</strong>
                <span>Currently learning containerization fundamentals for portable dev environments.</span>
              </div>
            </div>
          </div>

          <!-- Contact Tab (Matches Screenshot) -->
          <div class="dash-panel" id="panel-contact">
            <div class="dash-header">
              <h3 class="dash-title">Have an Idea? Let's Build It.</h3>
              <div class="dash-chips"><span class="dash-chip">Open to Collab</span></div>
            </div>
            <div class="contact-grid">
              <div class="dash-card">
                <h3>Direct Links</h3>
                <p style="font-size: calc(13 * var(--u)); color: var(--muted); line-height: 1.55;">
                  Always interested in learning, building practical projects, and connecting with fellow builders.
                </p>
                <div class="contact-links">
                  <a class="contact-link" href="mailto:[YOUR EMAIL]">Email: [YOUR EMAIL]</a>
                  <a class="contact-row" href="https://github.com/mohammedayaan9043-creator" target="_blank" rel="noopener noreferrer">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="#f7e6c4" style="display:block;width:18px;height:18px;flex-shrink:0;" aria-hidden="true">
                      <path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
                    </svg>
                    <span>GitHub — mohammedayaan9043-creator</span>
                  </a>
                  <a class="contact-row" href="https://www.linkedin.com/in/mohammad-ayaan-undefined-5020ab386?utm_source=share_via&utm_content=profile&utm_medium=member_android" target="_blank" rel="noopener noreferrer">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="#f7e6c4" style="display:block;width:18px;height:18px;flex-shrink:0;" aria-hidden="true">
                      <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z" />
                    </svg>
                    <span>LinkedIn — Mohammad Ayaan</span>
                  </a>
                  <a class="contact-row" href="https://www.linkedin.com/in/mohammad-ayaan-undefined-5020ab386?utm_source=share_via&utm_content=profile&utm_medium=member_android" target="_blank" rel="noopener noreferrer">
                    <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                      <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z" />
                    </svg>
                    <span>LinkedIn — Mohammed Ayaan</span>
                  </a>
                </div>
              </div>
              <div class="dash-card">
                <form class="contact-form" id="contactForm" novalidate>
                  <input class="cf-input" id="cfName" type="text" placeholder="Your Name" required />
                  <input class="cf-input" id="cfEmail" type="email" placeholder="Your Email" required />
                  <textarea class="cf-textarea" id="cfMsg" placeholder="Tell me about your idea or project..." required></textarea>
                  <button class="cf-submit" type="submit">Send Message</button>
                  <div class="cf-status" id="cfStatus" role="status" aria-live="polite"></div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    (() => {
      const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

      // Utility: Fritsch–Carlson monotone cubic spline
      function makeTrack(points) {
        const n = points.length;
        const x = points.map(p => p[0]);
        const y = points.map(p => p[1]);
        if (n === 1) return () => y[0];
        const dx = new Array(n - 1);
        const dy = new Array(n - 1);
        const m = new Array(n - 1);
        for (let i = 0; i < n - 1; i++) {
          dx[i] = x[i + 1] - x[i];
          dy[i] = y[i + 1] - y[i];
          m[i] = dy[i] / (dx[i] || 1e-6);
        }
        const t = new Array(n).fill(0);
        for (let i = 1; i < n - 1; i++) {
          if (m[i - 1] * m[i] <= 0) {
            t[i] = 0;
          } else {
            const w1 = 2 * dx[i] + dx[i - 1];
            const w2 = dx[i] + 2 * dx[i - 1];
            t[i] = (w1 + w2) / (w1 / m[i - 1] + w2 / m[i]);
          }
        }
        return (v) => {
          if (v <= x[0]) return y[0];
          if (v >= x[n - 1]) return y[n - 1];
          let lo = 0, hi = n - 2;
          while (lo <= hi) {
            const mid = (lo + hi) >> 1;
            if (x[mid] <= v && v <= x[mid + 1]) { lo = mid; break; }
            if (v < x[mid]) hi = mid - 1;
            else lo = mid + 1;
          }
          const h = dx[lo] || 1e-6;
          const u = (v - x[lo]) / h;
          const u2 = u * u, u3 = u2 * u;
          return (2 * u3 - 3 * u2 + 1) * y[lo] +
                 (u3 - 2 * u2 + u) * h * t[lo] +
                 (-2 * u3 + 3 * u2) * y[lo + 1] +
                 (u3 - u2) * h * t[lo + 1];
        };
      }

      const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
      const lerp = (a, b, t) => a + (b - a) * t;
      const easeOutCubic = t => 1 - Math.pow(1 - clamp(t, 0, 1), 3);

      // Smooth story-position navigation
      document.querySelectorAll('[data-scroll]').forEach(el => {
        el.addEventListener('click', (e) => {
          e.preventDefault();
          const sTarget = parseFloat(el.getAttribute('data-scroll') || '0');
          const K = 0.22 * window.innerHeight;
          window.scrollTo({ top: sTarget * K, behavior: reducedMotion ? 'auto' : 'smooth' });
        });
      });

      // Piecewise-linear s -> tau mapping
      const S_MAP = [0, 2.5, 3.0, 10.5, 11.1, 18.0];
      const T_MAP = [3.2, 5.7, 7.0, 14.5, 15.7, 22.6];
      function sToTau(s) {
        if (s <= S_MAP[0]) return T_MAP[0];
        if (s >= S_MAP[S_MAP.length - 1]) return T_MAP[T_MAP.length - 1];
        for (let i = 0; i < S_MAP.length - 1; i++) {
          if (s >= S_MAP[i] && s <= S_MAP[i + 1]) {
            const u = (s - S_MAP[i]) / (S_MAP[i + 1] - S_MAP[i]);
            return lerp(T_MAP[i], T_MAP[i + 1], u);
          }
        }
        return T_MAP[0];
      }

      // Story tracks
      const introLenTrack = makeTrack([[0.2,0],[0.4,0.26],[0.6,0.43],[1.0,0.72],[1.5,0.9],[2.1,1.0]]);
      const camDollyTrack = makeTrack([[3.2,0],[3.6,0.5],[4.0,2.4],[4.4,3.2],[5.4,3.5],[7.0,3.2],[9.5,2.2],[12.0,1.2],[15.5,0.4],[18.5,0]]);
      const camYawTrack = makeTrack([[3.2,0],[4.6,0.18],[7.0,0.1],[9.5,0],[18.5,0]]);
      const heroDropTrack = makeTrack([[3.2,0],[4.6,0.25],[7.0,0.22],[9.2,0.22],[11.6,0.3]]);
      const heroWaveTrack = makeTrack([[3.2,0.012],[4.6,0.23],[7.0,0.18],[8.4,0.06]]);
      const heroCurlTrack = makeTrack([[3.2,0],[4.6,0.35],[7.0,0.2],[8.4,0.08]]);
      const wallXTrack = makeTrack([[3.2,0.47],[3.6,0.48],[4.6,0.53],[7.0,0.55]]);
      const wallGlowTrack = makeTrack([[3.2,0],[3.4,1],[7.2,1],[8.2,0]]);
      const heroSpreadMult = makeTrack([[7.0,1],[8.4,0.38]]);
      const heroAlphaTrack = makeTrack([[7.0,1],[8.4,0.75],[9.2,0.75],[11.6,0]]);
      const heroShiftXTrack = makeTrack([[9.2,0],[11.6,0.32]]);

      const brushRevealTrack = makeTrack([[4.6,0],[4.7,0.2],[4.85,0.38],[5.0,0.52],[5.2,0.68],[5.5,0.86],[5.9,1]]);
      const brushWidthTrack = makeTrack([[4.6,2.8],[7.0,2.8],[8.2,1.9]]);
      const brushDroopTrack = makeTrack([[4.6,2.2],[7.0,2.0],[7.6,0.9],[8.2,0.2],[9.2,0.1]]);
      const brushSpreadTrack = makeTrack([[4.6,1.0],[7.0,1.1],[8.2,1.8],[9.2,2.2]]);
      const brushOxTrack = makeTrack([[4.6,0.6],[7.0,0.6],[9.8,1.08]]);
      const brushOyTrack = makeTrack([[4.6,0.5],[7.0,0.5],[9.8,0.18]]);
      const brushAlphaTrack = makeTrack([[4.5,0],[4.65,1],[11.2,1],[12.3,0]]);
      const w2XTrack = makeTrack([[8.5,0.38],[9.1,0.49],[9.25,0.52],[9.8,0.58],[10.5,0.62],[11.5,0.7]]);
      const w2GlowTrack = makeTrack([[8.55,0],[9.0,1],[10.4,1],[11.2,0]]);

      const beamRevealTrack = makeTrack([[9.0,0],[9.3,0.2],[9.6,0.45],[10.0,0.8],[10.4,1]]);
      const beamOxTrack = makeTrack([[9.0,0.52],[9.8,0.58],[10.5,0.62],[11.2,0.66],[12.2,0.5]]);
      const beamRollTrack = makeTrack([[9.0,0],[12.0,-0.35],[12.4,-0.52],[12.8,-0.7],[13.1,-1.15],[13.4,-1.8],[13.7,-2.62],[14.0,-3.1],[14.5,-Math.PI]]);
      const beamHourglassTrack = makeTrack([[12.8,0],[14.0,1],[15.7,1]]);
      const beamTwistTrack = makeTrack([[12.8,0.6],[14.5,2.75],[16.0,3.2]]);
      const beamRingTrack = makeTrack([[12.4,0.4],[13.4,0.62],[14.0,1.0],[14.5,1.35],[15.7,1.35],[16.4,0.03]]);
      const beamTubeTrack = makeTrack([[15.7,0],[16.3,1]]);
      const beamScaleTrack = makeTrack([[16.0,0.7],[16.4,0.82],[16.9,0.98],[17.3,1.08],[17.7,1.22],[18.1,1.5],[18.4,1.9]]);
      const beamZTrack = makeTrack([[16.0,0],[16.6,0.6],[17.1,0.9],[17.5,1.4],[18.0,3.0],[18.4,4.4]]);
      const beamDriftXTrack = makeTrack([[16.0,0],[18.4,0.7]]);
      const beamTiltXTrack = makeTrack([[16.0,0],[18.4,0.9]]);
      const beamAlphaTrack = makeTrack([[8.95,0],[9.15,1],[18.2,1],[18.6,0]]);
      const beamDofFocusTrack = makeTrack([[12.8,6.0],[13.4,15.0],[14.2,6.0]]);

      const irisInnerTrack = makeTrack([[18.6,0.03],[18.8,0.04],[19.2,0.09],[19.6,0.16],[20.2,0.32]]);
      const irisOuterTrack = makeTrack([[18.6,0.05],[18.8,0.09],[19.2,0.19],[19.6,0.45],[20.2,0.95]]);
      const irisTiltTrack = makeTrack([[18.6,0.8],[20.2,0.5]]);
      const irisYTrack = makeTrack([[18.6,0.5],[20.2,0.4]]);
      const irisAlphaTrack = makeTrack([[18.55,0],[18.85,1],[21.5,0.85],[22.6,0.65]]);
      const dashRiseTrack = makeTrack([[19.3,0],[20.2,0.45],[21.4,0.85],[22.6,1]]);

      // Scramble helper
      const CHARS = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
      function renderScramble(el, target, elapsed, start, doneImmediate) {
        if (doneImmediate) {
          el.textContent = target;
          return;
        }
        const t = elapsed - start;
        if (t < 0) {
          el.textContent = '';
          return;
        }
        const step = 0.028;
        const resolved = Math.floor(t / step);
        if (resolved >= target.length) {
          el.textContent = target;
          return;
        }
        let html = '';
        for (let i = 0; i < target.length; i++) {
          const ch = target[i];
          if (ch === ' ') {
            html += ' ';
          } else if (i < resolved) {
            html += ch;
          } else {
            const idx = (Math.floor(t * 24) + i * 7) % CHARS.length;
            html += `<span class="scram-dim">${CHARS[idx]}</span>`;
          }
        }
        el.innerHTML = html;
      }

      // DOM refs
      const navEl = document.getElementById('nav');
      const heroEl = document.getElementById('hero');
      const heroEye = document.getElementById('heroEye');
      const heroL1 = document.getElementById('heroL1');
      const heroL2 = document.getElementById('heroL2');
      const heroCopy = document.getElementById('heroCopy');
      const heroBtn1 = document.getElementById('heroBtn1');
      const heroBtn2 = document.getElementById('heroBtn2');

      const secBEl = document.getElementById('secB');
      const secBEye = document.getElementById('secBEye');
      const secBL1 = document.getElementById('secBL1');
      const secBL2 = document.getElementById('secBL2');
      const secBCopy = document.getElementById('secBCopy');

      const secCEl = document.getElementById('secC');
      const secCEye = document.getElementById('secCEye');
      const secCL1 = document.getElementById('secCL1');
      const secCL2 = document.getElementById('secCL2');

      const dashWrap = document.getElementById('dashWrap');
      const dashEl = document.getElementById('dash');

      // Dashboard Tab Switching
      function activateTab(tabName) {
        document.querySelectorAll('.dash-tab').forEach(btn => {
          btn.classList.toggle('active', btn.getAttribute('data-tab') === tabName);
        });
        document.querySelectorAll('.dash-panel').forEach(panel => {
          panel.classList.toggle('active', panel.id === 'panel-' + tabName);
        });
      }

      document.querySelectorAll('.dash-tab').forEach(btn => {
        btn.addEventListener('click', () => activateTab(btn.getAttribute('data-tab')));
      });

      document.querySelectorAll('[data-goto-tab]').forEach(el => {
        el.addEventListener('click', () => activateTab(el.getAttribute('data-goto-tab')));
      });

      // Validated Contact Form
      const contactForm = document.getElementById('contactForm');
      const cfStatus = document.getElementById('cfStatus');
      if (contactForm) {
        contactForm.addEventListener('submit', (e) => {
          e.preventDefault();
          const name = document.getElementById('cfName').value.trim();
          const email = document.getElementById('cfEmail').value.trim();
          const msg = document.getElementById('cfMsg').value.trim();
          if (!name || !email || !msg) {
            cfStatus.textContent = 'Please fill in all fields before sending.';
            return;
          }
          if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
            cfStatus.textContent = 'Please enter a valid email address.';
            return;
          }
          cfStatus.textContent = 'Thanks! Your message has been validated and prepared.';
          contactForm.reset();
        });
      }

      // WebGL2 Setup
      const canvas = document.getElementById('gl');
      const gl = canvas.getContext('webgl2', { alpha: false, antialias: false, powerPreference: 'high-performance' });
      const hasFloat = gl ? !!gl.getExtension('EXT_color_buffer_float') : false;

      function compile(type, src) {
        const s = gl.createShader(type);
        gl.shaderSource(s, src);
        gl.compileShader(s);
        if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) {
          console.error(gl.getShaderInfoLog(s));
        }
        return s;
      }

      function link(vsSrc, fsSrc) {
        const p = gl.createProgram();
        gl.attachShader(p, compile(gl.VERTEX_SHADER, vsSrc));
        gl.attachShader(p, compile(gl.FRAGMENT_SHADER, fsSrc));
        gl.linkProgram(p);
        if (!gl.getProgramParameter(p, gl.LINK_STATUS)) {
          console.error(gl.getProgramInfoLog(p));
        }
        return p;
      }

      let seed = 1337;
      function rand() {
        seed = (seed * 16807) % 2147483647;
        return (seed - 1) / 2147483646;
      }

      function makeSeeds(count) {
        const a = new Float32Array(count * 4);
        const b = new Float32Array(count * 4);
        for (let i = 0; i < count; i++) {
          a[i * 4 + 0] = rand(); a[i * 4 + 1] = rand(); a[i * 4 + 2] = rand(); a[i * 4 + 3] = rand();
          b[i * 4 + 0] = rand(); b[i * 4 + 1] = rand(); b[i * 4 + 2] = rand(); b[i * 4 + 3] = rand();
        }
        return { a, b };
      }

      let sceneFBO, qFBO1, qFBO2, eFBO1, eFBO2;
      let width = 1, height = 1, dpr = 1;

      function createRT(w, h) {
        const tex = gl.createTexture();
        gl.bindTexture(gl.TEXTURE_2D, tex);
        const internal = hasFloat ? gl.RGBA16F : gl.RGBA8;
        const type = hasFloat ? gl.HALF_FLOAT : gl.UNSIGNED_BYTE;
        gl.texImage2D(gl.TEXTURE_2D, 0, internal, w, h, 0, gl.RGBA, type, null);
        gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
        gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
        gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
        gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
        const fb = gl.createFramebuffer();
        gl.bindFramebuffer(gl.FRAMEBUFFER, fb);
        gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0, gl.TEXTURE_2D, tex, 0);
        return { fb, tex, w, h };
      }

      function destroyRT(rt) {
        if (!rt) return;
        gl.deleteTexture(rt.tex);
        gl.deleteFramebuffer(rt.fb);
      }

      function resize() {
        dpr = Math.min(window.devicePixelRatio || 1, 1.6);
        width = Math.max(1, Math.floor(window.innerWidth * dpr));
        height = Math.max(1, Math.floor(window.innerHeight * dpr));
        canvas.width = width;
        canvas.height = height;
        if (!gl) return;
        destroyRT(sceneFBO); destroyRT(qFBO1); destroyRT(qFBO2); destroyRT(eFBO1); destroyRT(eFBO2);
        sceneFBO = createRT(width, height);
        const qw = Math.max(1, width >> 2), qh = Math.max(1, height >> 2);
        const ew = Math.max(1, width >> 3), eh = Math.max(1, height >> 3);
        qFBO1 = createRT(qw, qh);
        qFBO2 = createRT(qw, qh);
        eFBO1 = createRT(ew, eh);
        eFBO2 = createRT(ew, eh);
      }

      // Shaders
      const QUAD_VS = `#version 300 es
        in vec2 aPos;
        out vec2 vUv;
        void main() {
          vUv = aPos * 0.5 + 0.5;
          gl_Position = vec4(aPos, 0.0, 1.0);
        }
      `;

      const BLUR_FS = `#version 300 es
        precision highp float;
        in vec2 vUv;
        uniform sampler2D uTex;
        uniform vec2 uDir;
        out vec4 fragColor;
        void main() {
          float w[5];
          w[0] = 0.227027;
          w[1] = 0.1945946;
          w[2] = 0.1216216;
          w[3] = 0.054054;
          w[4] = 0.016216;
          vec3 col = texture(uTex, vUv).rgb * w[0];
          for (int i = 1; i < 5; i++) {
            vec2 off = uDir * float(i);
            col += texture(uTex, vUv + off).rgb * w[i];
            col += texture(uTex, vUv - off).rgb * w[i];
          }
          fragColor = vec4(col, 1.0);
        }
      `;

      const COMP_FS = `#version 300 es
        precision highp float;
        in vec2 vUv;
        uniform sampler2D uSharp;
        uniform sampler2D uBlurQ;
        uniform sampler2D uBlurE;
        out vec4 fragColor;
        void main() {
          vec3 c = texture(uSharp, vUv).rgb
                 + texture(uBlurQ, vUv).rgb * 0.26
                 + texture(uBlurE, vUv).rgb * 0.34;
          vec3 mapped = 1.0 - exp(-c * 0.95);
          vec3 stage = vec3(0.0549, 0.0353, 0.0157);
          stage *= stage;
          vec3 lin = stage + mapped;
          fragColor = vec4(sqrt(max(lin, 0.0)), 1.0);
        }
      `;

      const STRAND_VS = `#version 300 es
        precision highp float;
        in vec2 aVert;
        in vec4 aSeed1;
        in vec4 aSeed2;

        uniform vec2 uRes;
        uniform float uDpr;
        uniform float uTime;
        uniform int uMode;
        uniform float uCount;
        uniform float uReveal;
        uniform float uAlpha;
        uniform float uWidth;
        uniform float uFocus;
        uniform float uDof;
        uniform float uDolly;
        uniform float uYaw;
        uniform vec2 uOrigin;
        uniform float uLen;
        uniform float uSpread;
        uniform float uWaveAmp;
        uniform float uDroop;
        uniform float uCurl;
        uniform float uWallX;
        uniform float uWallDim;

        uniform float uRoll;
        uniform float uHourglass;
        uniform float uTwist;
        uniform float uRingR;
        uniform float uTube;
        uniform float uTubeScale;
        uniform float uTubeZ;
        uniform float uTubeDriftX;
        uniform float uTubeTiltX;

        uniform float uIrisIn;
        uniform float uIrisOut;
        uniform float uIrisTilt;

        out float vSide;
        out float vS;
        out float vAlpha;
        out float vRim;
        out vec3 vColor;

        const float PI = 3.14159265359;

        vec3 rotY(vec3 p, float a) {
          float c = cos(a), s = sin(a);
          return vec3(c * p.x + s * p.z, p.y, -s * p.x + c * p.z);
        }
        vec3 rotX(vec3 p, float a) {
          float c = cos(a), s = sin(a);
          return vec3(p.x, c * p.y - s * p.z, s * p.y + c * p.z);
        }
        vec3 rotZ(vec3 p, float a) {
          float c = cos(a), s = sin(a);
          return vec3(c * p.x - s * p.y, s * p.x + c * p.y, p.z);
        }

        vec3 tubePath(float t) {
          vec3 pts[16];
          pts[0] = vec3(-2.6, -1.25, -0.4);
          pts[1] = vec3(-1.95, -0.95, -0.2);
          pts[2] = vec3(-1.35, -0.35, 0.1);
          pts[3] = vec3(-0.85, 0.45, 0.35);
          pts[4] = vec3(-0.4, 0.98, 0.45);
          pts[5] = vec3(0.1, 1.08, 0.3);
          pts[6] = vec3(0.55, 0.78, 0.05);
          pts[7] = vec3(0.72, 0.22, -0.25);
          pts[8] = vec3(0.52, -0.38, -0.42);
          pts[9] = vec3(0.12, -0.76, -0.35);
          pts[10] = vec3(-0.32, -0.72, -0.1);
          pts[11] = vec3(-0.45, -0.28, 0.25);
          pts[12] = vec3(-0.18, 0.18, 0.48);
          pts[13] = vec3(0.42, 0.28, 0.38);
          pts[14] = vec3(1.28, 0.05, 0.1);
          pts[15] = vec3(2.5, -0.45, -0.3);

          float f = clamp(t, 0.0, 0.9999) * 15.0;
          int i = int(floor(f));
          float u = fract(f);
          vec3 p0 = pts[max(i - 1, 0)];
          vec3 p1 = pts[i];
          vec3 p2 = pts[min(i + 1, 15)];
          vec3 p3 = pts[min(i + 2, 15)];
          return 0.5 * ((2.0 * p1) + (-p0 + p2) * u +
            (2.0 * p0 - 5.0 * p1 + 4.0 * p2 - p3) * u * u +
            (-p0 + 3.0 * p1 - 3.0 * p2 + p3) * u * u * u);
        }

        vec3 evalCurve(float sNorm, float HW, float HH) {
          if (uMode == 0) {
            float ox = (uOrigin.x - 0.5) * 2.0 * HW;
            float oy = (0.5 - uOrigin.y) * 2.0 * HH;
            float layer = floor(aSeed1.y * 7.0) / 6.0 - 0.5;
            float angRaw = mix((aSeed1.x - 0.5) * 2.0, layer * 1.9, step(0.45, aSeed2.x));
            float theta0 = angRaw * uSpread * 0.55;
            float len = uLen * HW * (0.78 + 0.36 * aSeed1.z);
            float ds = (len * sNorm) / 20.0;
            float px = ox, py = oy, pz = 0.0;
            float freq = 1.6 + aSeed2.y * 2.0;
            float phase = aSeed2.z * 6.28318;
            float spd = 0.8 + aSeed2.w * 0.9;
            float amp = uWaveAmp * (0.5 + aSeed1.w);
            float az = (aSeed2.x - 0.5) * 1.4;
            for (int i = 0; i < 20; i++) {
              float t = (float(i) + 0.5) / 20.0 * sNorm;
              float bend = mix(1.0 - exp(-t * 4.5), 1.0 - exp(-t * t * 9.0), aSeed2.w);
              float wave = sin(t * freq * 3.0 + phase - uTime * spd * 1.4) * amp * smoothstep(0.0, 0.35, t);
              float curl = aSeed1.w * (1.0 - aSeed2.z) * theta0 * 0.55 * uCurl * t;
              float h = theta0 * bend + wave + curl - uDroop * t * t * 0.95;
              h = max(h, -1.62);
              px -= cos(h) * ds;
              py += sin(h) * ds;
              pz += sin(az) * ds * 0.32 * (t + 0.15);
            }
            return vec3(px, py, pz);
          } else if (uMode == 1) {
            float idx = floor(aSeed1.x * 72.0);
            float ph = (idx / 72.0) * PI * 2.0;
            float phFree = aSeed1.x * PI * 2.0;
            float angle = mix(phFree, ph, uHourglass);

            float hornX = (0.5 - sNorm) * 3.4 * HW * 0.55;
            float hr = mix(0.04, 0.4, smoothstep(0.0, 0.65, sNorm)) * mix(1.0, 0.22, smoothstep(0.75, 1.0, sNorm));
            vec3 hornP = vec3(
              (uOrigin.x - 0.5) * 2.0 * HW + hornX,
              (0.5 - uOrigin.y) * 2.0 * HH + sin(angle) * hr * (0.4 + 0.6 * aSeed1.y),
              cos(angle) * hr
            );

            vec3 ringA = vec3(-1.35 * HW * 0.6, sin(angle) * uRingR, cos(angle) * uRingR);
            vec3 ringB = vec3( 1.35 * HW * 0.6, sin(angle + uTwist) * uRingR, cos(angle + uTwist) * uRingR);
            vec3 hgP = mix(ringA, ringB, sNorm);

            vec3 p = mix(hornP, hgP, uHourglass);
            p = rotZ(p, uRoll);

            vec3 tc = tubePath(sNorm);
            float tr = mix(0.045, 0.05, sNorm);
            vec3 tP = tc * uTubeScale + vec3(sin(phFree) * tr, cos(phFree) * tr, sin(phFree * 2.0) * tr * 0.5);
            tP = rotX(tP, uTubeTiltX);
            tP += vec3(-uTubeDriftX, -uTubeDriftX * 0.35, uTubeZ);

            return mix(p, tP, uTube);
          } else {
            float ang = aSeed1.x * PI * 2.0;
            float rVar = 0.86 + 0.24 * aSeed1.y;
            float r = mix(uIrisIn, uIrisOut, sNorm) * rVar;
            float coneZ = -sNorm * 0.35;
            vec3 p = vec3(cos(ang) * r, sin(ang) * r, coneZ);
            p = rotX(p, uIrisTilt);
            p.y += (0.5 - uOrigin.y) * 2.0 * HH;
            return p;
          }
        }

        vec4 proj(vec3 p, float HW, float HH, out float wOut) {
          vec3 q = p;
          if (uMode == 0) {
            q = rotY(q, uYaw);
            q.z += uDolly;
          }
          float camZ = 6.0;
          float w = max(0.18, camZ - q.z);
          wOut = w;
          float fov = radians(30.0);
          float f = 1.0 / tan(fov * 0.5);
          float aspect = uRes.x / max(1.0, uRes.y);
          return vec4((q.x * f / aspect) / w, (q.y * f) / w, 0.0, 1.0);
        }

        void main() {
          float aspect = uRes.x / max(1.0, uRes.y);
          float HH = 6.0 * tan(radians(15.0));
          float HW = HH * aspect;

          float instNorm = float(gl_InstanceID) / max(1.0, uCount);
          float vis = step(instNorm, uReveal);

          float s = aVert.x;
          float sPrev = max(0.0, s - 0.015);
          float sNext = min(1.0, s + 0.015);

          float w0, w1, w2;
          vec3 p0 = evalCurve(s, HW, HH);
          vec3 p1 = evalCurve(sPrev, HW, HH);
          vec3 p2 = evalCurve(sNext, HW, HH);

          vec4 c0 = proj(p0, HW, HH, w0);
          vec4 c1 = proj(p1, HW, HH, w1);
          vec4 c2 = proj(p2, HW, HH, w2);

          vec2 dir = normalize((c2.xy - c1.xy) * uRes + vec2(1e-5, 0.0));
          vec2 nrm = vec2(-dir.y, dir.x);

          float baseW = uWidth * uDpr * (6.0 / w0) * (0.55 + 0.9 * aSeed1.z);
          float dofW = abs(w0 - uFocus) * uDof * uDpr;
          float totalW = baseW + dofW;
          float alphaComp = baseW / max(0.5, totalW);

          vec2 offset = nrm * aVert.y * (totalW / uRes) * 2.0;
          gl_Position = vec4(c0.xy + offset, 0.0, 1.0);

          vSide = aVert.y;
          vS = s;

          float tipFade = smoothstep(uReveal, max(0.0, uReveal - 0.06), s);
          float wallMask = 1.0;
          if (uMode == 0 && uWallDim > 0.0) {
            float sx = c0.x * 0.5 + 0.5;
            float edge = uWallX + (aSeed1.w - 0.5) * 0.035;
            wallMask = mix(1.0, mix(0.3, 1.0, smoothstep(edge - 0.04, edge + 0.02, sx)), uWallDim);
          }

          vRim = 1.0;
          if (uMode == 1 && uTube > 0.01) {
            float ph = aSeed1.x * PI * 2.0;
            float r = abs(cos(ph));
            float satin = mix(0.12, 1.5, r * r);
            vRim = mix(1.0, satin, uTube);
          }

          vec3 hi = vec3(0.9686, 0.9020, 0.7686); hi *= hi;
          vec3 gold = vec3(0.9059, 0.7412, 0.3922); gold *= gold;
          vec3 deep = vec3(0.6471, 0.4314, 0.2118); deep *= deep;

          vec3 col = mix(gold, deep, s * 0.9);
          col = mix(hi, col, smoothstep(0.0, 0.45, s));
          if (uMode == 2) {
            col = mix(hi * 1.4, mix(gold, deep, s), smoothstep(0.0, 0.75, s));
          }
          vColor = col;

          float irisFade = (uMode == 2) ? mix(1.1, 0.7, s) : 1.0;
          vAlpha = uAlpha * vis * tipFade * alphaComp * wallMask * vRim * irisFade * (0.28 + 0.55 * aSeed2.z);
        }
      `;

      const STRAND_FS = `#version 300 es
        precision highp float;
        in float vSide;
        in float vS;
        in float vAlpha;
        in float vRim;
        in vec3 vColor;
        out vec4 fragColor;
        void main() {
          float x = vSide * 2.2;
          float body = exp(-x * x * 2.4);
          float core = exp(-x * x * 14.0);
          float a = (body * 0.55 + core * 0.85) * vAlpha;
          fragColor = vec4(vColor * a, a);
        }
      `;

      const POINT_VS = `#version 300 es
        precision highp float;
        in vec4 aSeed;
        uniform vec2 uRes;
        uniform float uDpr;
        uniform float uTime;
        uniform float uWallX;
        uniform float uAlpha;
        uniform int uKind;
        out float vAlpha;
        out float vSoft;
        void main() {
          if (uKind == 0) {
            float isBig = step(0.93, aSeed.w);
            float onWall = step(0.38, aSeed.z);
            float sx = mix(uWallX + (aSeed.x - 0.5) * 0.25, uWallX + (aSeed.x - 0.5) * 0.032 - 0.008, onWall);
            float sy = aSeed.y;
            gl_Position = vec4(sx * 2.0 - 1.0, (0.5 - sy) * 2.0, 0.0, 1.0);
            float sz = (3.0 + aSeed.x * aSeed.x * 10.0) * uDpr;
            gl_PointSize = mix(min(sz, 13.0 * uDpr), min(sz * 7.0, 110.0 * uDpr), isBig);
            float twinkle = 0.7 + 1.2 * (0.5 + 0.5 * sin(uTime * 2.2 + aSeed.y * 19.0));
            vAlpha = uAlpha * twinkle * mix(1.0, 0.16, isBig);
            vSoft = mix(0.6, 1.0, isBig);
          } else {
            float sx = fract(aSeed.x - uTime * (0.006 + aSeed.z * 0.008));
            float sy = aSeed.y + sin(uTime * 0.4 + aSeed.w * 6.28) * 0.025;
            gl_Position = vec4(sx * 2.0 - 1.0, (0.5 - sy) * 2.0, 0.0, 1.0);
            gl_PointSize = (10.0 + aSeed.z * aSeed.z * 150.0) * uDpr;
            vAlpha = uAlpha * 0.42;
            vSoft = 1.0;
          }
        }
      `;

      const POINT_FS = `#version 300 es
        precision highp float;
        in float vAlpha;
        in float vSoft;
        out vec4 fragColor;
        void main() {
          vec2 d = gl_PointCoord - 0.5;
          float r = length(d) * 2.0;
          if (r > 1.0) discard;
          float g = exp(-r * r * mix(5.5, 2.8, vSoft));
          vec3 hi = vec3(0.9686, 0.9020, 0.7686); hi *= hi;
          fragColor = vec4(hi * g * vAlpha, g * vAlpha);
        }
      `;

      let progStrand, progBlur, progComp, progPoint;
      let quadVAO, strandVAO, ptWallVAO, ptBokehVAO;
      let uStrand = {}, uBlur = {}, uComp = {}, uPt = {};

      if (gl) {
        progStrand = link(STRAND_VS, STRAND_FS);
        progBlur = link(QUAD_VS, BLUR_FS);
        progComp = link(QUAD_VS, COMP_FS);
        progPoint = link(POINT_VS, POINT_FS);

        ['uRes','uDpr','uTime','uMode','uCount','uReveal','uAlpha','uWidth','uFocus','uDof','uDolly','uYaw','uOrigin','uLen','uSpread','uWaveAmp','uDroop','uCurl','uWallX','uWallDim','uRoll','uHourglass','uTwist','uRingR','uTube','uTubeScale','uTubeZ','uTubeDriftX','uTubeTiltX','uIrisIn','uIrisOut','uIrisTilt']
          .forEach(k => uStrand[k] = gl.getUniformLocation(progStrand, k));
        ['uTex','uDir'].forEach(k => uBlur[k] = gl.getUniformLocation(progBlur, k));
        ['uSharp','uBlurQ','uBlurE'].forEach(k => uComp[k] = gl.getUniformLocation(progComp, k));
        ['uRes','uDpr','uTime','uWallX','uAlpha','uKind'].forEach(k => uPt[k] = gl.getUniformLocation(progPoint, k));

        quadVAO = gl.createVertexArray();
        gl.bindVertexArray(quadVAO);
        const qb = gl.createBuffer();
        gl.bindBuffer(gl.ARRAY_BUFFER, qb);
        gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1,-1, 1,-1, -1,1, 1,1]), gl.STATIC_DRAW);
        gl.enableVertexAttribArray(0);
        gl.vertexAttribPointer(0, 2, gl.FLOAT, false, 0, 0);

        const segs = 96;
        const verts = new Float32Array((segs + 1) * 4);
        for (let i = 0; i <= segs; i++) {
          const s = i / segs;
          verts[i * 4 + 0] = s; verts[i * 4 + 1] = -1;
          verts[i * 4 + 2] = s; verts[i * 4 + 3] = 1;
        }
        const seeds = makeSeeds(720);

        strandVAO = gl.createVertexArray();
        gl.bindVertexArray(strandVAO);
        const vb = gl.createBuffer();
        gl.bindBuffer(gl.ARRAY_BUFFER, vb);
        gl.bufferData(gl.ARRAY_BUFFER, verts, gl.STATIC_DRAW);
        const locV = gl.getAttribLocation(progStrand, 'aVert');
        gl.enableVertexAttribArray(locV);
        gl.vertexAttribPointer(locV, 2, gl.FLOAT, false, 0, 0);

        const sb1 = gl.createBuffer();
        gl.bindBuffer(gl.ARRAY_BUFFER, sb1);
        gl.bufferData(gl.ARRAY_BUFFER, seeds.a, gl.STATIC_DRAW);
        const locS1 = gl.getAttribLocation(progStrand, 'aSeed1');
        gl.enableVertexAttribArray(locS1);
        gl.vertexAttribPointer(locS1, 4, gl.FLOAT, false, 0, 0);
        gl.vertexAttribDivisor(locS1, 1);

        const sb2 = gl.createBuffer();
        gl.bindBuffer(gl.ARRAY_BUFFER, sb2);
        gl.bufferData(gl.ARRAY_BUFFER, seeds.b, gl.STATIC_DRAW);
        const locS2 = gl.getAttribLocation(progStrand, 'aSeed2');
        gl.enableVertexAttribArray(locS2);
        gl.vertexAttribPointer(locS2, 4, gl.FLOAT, false, 0, 0);
        gl.vertexAttribDivisor(locS2, 1);

        ptWallVAO = gl.createVertexArray();
        gl.bindVertexArray(ptWallVAO);
        const wb = gl.createBuffer();
        gl.bindBuffer(gl.ARRAY_BUFFER, wb);
        gl.bufferData(gl.ARRAY_BUFFER, makeSeeds(300).a, gl.STATIC_DRAW);
        const locP = gl.getAttribLocation(progPoint, 'aSeed');
        gl.enableVertexAttribArray(locP);
        gl.vertexAttribPointer(locP, 4, gl.FLOAT, false, 0, 0);

        ptBokehVAO = gl.createVertexArray();
        gl.bindVertexArray(ptBokehVAO);
        const bb = gl.createBuffer();
        gl.bindBuffer(gl.ARRAY_BUFFER, bb);
        gl.bufferData(gl.ARRAY_BUFFER, makeSeeds(30).a, gl.STATIC_DRAW);
        gl.enableVertexAttribArray(locP);
        gl.vertexAttribPointer(locP, 4, gl.FLOAT, false, 0, 0);

        resize();
        window.addEventListener('resize', resize);
      }

      let sSm = 0;
      let startTs = performance.now();
      let lastTs = startTs;

      function frame(now) {
        const dt = Math.min(0.05, (now - lastTs) / 1000);
        lastTs = now;
        const elapsed = (now - startTs) / 1000;
        const introT = reducedMotion ? 10 : elapsed;

        const K = 0.22 * window.innerHeight;
        const targetS = clamp(window.scrollY / Math.max(1, K), 0, 18);
        sSm = reducedMotion ? targetS : (targetS + (sSm - targetS) * Math.exp(-dt / 0.15));
        const tau = sToTau(sSm);
        const portrait = window.innerWidth <= 820 || (window.innerWidth / Math.max(1, window.innerHeight)) < 1;

        // Intro DOM
        navEl.style.opacity = reducedMotion ? '1' : String(clamp((introT - 0.067) / 0.063, 0, 1));
        renderScramble(heroEye, 'DEVELOPER · BUILDER · DESIGNER', introT, 0.13, reducedMotion);
        renderScramble(heroL1, 'Mohammed', introT, 0.13, reducedMotion);
        renderScramble(heroL2, 'Ayaan', introT, 0.40, reducedMotion);
        heroBtn1.style.clipPath = `inset(0 ${(1 - easeOutCubic((introT - 0.83) / 0.30)) * 100}% 0 0 round 999px)`;
        heroCopy.style.opacity = reducedMotion ? '1' : String(clamp((introT - 0.97) / 0.33, 0, 1));
        heroBtn2.style.opacity = reducedMotion ? '1' : String(clamp((introT - 1.17) / 0.13, 0, 1));

        // Hero exit
        const hExit = clamp((tau - 3.6) / 0.35, 0, 1);
        heroEl.style.opacity = String(1 - hExit);
        heroEl.style.transform = portrait
          ? `translateY(${-hExit * 18}vh)`
          : `translateY(calc(-185 * var(--u) - ${hExit * 75}vh))`;
        heroEl.style.pointerEvents = hExit > 0.9 ? 'none' : 'auto';

        // Section B — About
        const bIn = tau >= 4.75 && tau <= 8.0;
        const bExit = clamp((tau - 7.0) / 0.9, 0, 1);
        secBEl.style.opacity = String(tau < 4.75 ? 0 : (1 - bExit));
        secBEl.style.transform = portrait
          ? `translateY(${-bExit * 16}vh)`
          : `translateY(calc(66 * var(--u) - ${bExit * 40}vh))`;
        if (bIn) {
          const bt = tau - 4.8;
          renderScramble(secBEye, 'ABOUT & APPROACH', bt, 0, reducedMotion);
          renderScramble(secBL1, 'One Builder.', bt, 0, reducedMotion);
          renderScramble(secBL2, 'Practical Digital Products.', bt, 0.27, reducedMotion);
          secBCopy.style.opacity = String(clamp(bt / 0.35, 0, 1));
        }

        // Section C — The Craft
        const cExit = clamp((tau - 15.75) / 0.7, 0, 1);
        secCEl.style.opacity = String(tau < 13.95 ? 0 : (1 - cExit));
        secCEl.style.transform = portrait
          ? `translateY(${-cExit * 16}vh)`
          : `translate(-50%, calc(168 * var(--u) - ${cExit * 35}vh))`;
        if (tau >= 13.95 && tau <= 16.6) {
          const ct = tau - 14.0;
          renderScramble(secCEye, 'SKILLSET & STACK', ct, 0, reducedMotion);
          renderScramble(secCL1, 'Learning. Building.', ct, 0, reducedMotion);
          renderScramble(secCL2, 'Shipping Every Day.', ct, 0.27, reducedMotion);
        }

        // Dashboard rise out of radial iris (tau 19.3 -> 22.6)
        const dP = clamp(dashRiseTrack(tau), 0, 1);
        const dOp = clamp((tau - 19.25) / 0.6, 0, 1);
        dashWrap.style.opacity = String(dOp);
        dashEl.style.transform = `translateY(${(1 - dP) * 62}vh) rotateX(${(1 - dP) * 48}deg)`;
        const dashReady = dOp > 0.25;
        dashEl.classList.toggle('is-interactive', dashReady);
        dashWrap.style.pointerEvents = dashReady ? 'auto' : 'none';

        // WebGL2 Render
        if (gl) {
          gl.bindFramebuffer(gl.FRAMEBUFFER, sceneFBO.fb);
          gl.viewport(0, 0, width, height);
          gl.clearColor(0, 0, 0, 1);
          gl.clear(gl.COLOR_BUFFER_BIT);
          gl.enable(gl.BLEND);
          gl.blendFunc(gl.ONE, gl.ONE);

          gl.useProgram(progStrand);
          gl.bindVertexArray(strandVAO);
          gl.uniform2f(uStrand.uRes, width, height);
          gl.uniform1f(uStrand.uDpr, dpr);
          gl.uniform1f(uStrand.uTime, elapsed);

          const lenIntro = reducedMotion ? 1.0 : introLenTrack(introT);
          const countIntro = reducedMotion ? 1.0 : lerp(0.3, 1.0, clamp((introT - 0.3) / 1.7, 0, 1));
          const dolly = camDollyTrack(tau);
          const heroYBase = portrait ? 0.36 : 0.55;
          const fanLenScale = portrait ? 1.5 : 1.0;
          const fanSpreadScale = portrait ? 0.85 : 1.0;

          const hAlpha = heroAlphaTrack(tau);
          if (hAlpha > 0.01) {
            gl.uniform1i(uStrand.uMode, 0);
            gl.uniform1f(uStrand.uCount, 300.0);
            gl.uniform1f(uStrand.uReveal, Math.min(lenIntro, countIntro));
            gl.uniform1f(uStrand.uAlpha, hAlpha * 0.85);
            gl.uniform1f(uStrand.uWidth, 1.85);
            gl.uniform1f(uStrand.uFocus, 6.0 - dolly * 0.9);
            gl.uniform1f(uStrand.uDof, 0.95);
            gl.uniform1f(uStrand.uDolly, dolly);
            gl.uniform1f(uStrand.uYaw, camYawTrack(tau));
            gl.uniform2f(uStrand.uOrigin, 1.0 + heroShiftXTrack(tau), heroYBase + heroDropTrack(tau));
            gl.uniform1f(uStrand.uLen, 2.1 * fanLenScale);
            gl.uniform1f(uStrand.uSpread, 2.05 * heroSpreadMult(tau) * fanSpreadScale);
            gl.uniform1f(uStrand.uWaveAmp, heroWaveTrack(tau));
            gl.uniform1f(uStrand.uDroop, 0.08);
            gl.uniform1f(uStrand.uCurl, heroCurlTrack(tau));
            gl.uniform1f(uStrand.uWallX, wallXTrack(tau));
            gl.uniform1f(uStrand.uWallDim, reducedMotion ? 1.0 : clamp((introT - 1.9) / 1.1, 0, 1));
            gl.drawArraysInstanced(gl.TRIANGLE_STRIP, 0, 194, 300);
          }

          const bAlpha = brushAlphaTrack(tau);
          if (bAlpha > 0.01) {
            gl.uniform1i(uStrand.uMode, 0);
            gl.uniform1f(uStrand.uCount, 460.0);
            gl.uniform1f(uStrand.uReveal, brushRevealTrack(tau));
            gl.uniform1f(uStrand.uAlpha, bAlpha * 0.72);
            gl.uniform1f(uStrand.uWidth, brushWidthTrack(tau));
            gl.uniform1f(uStrand.uFocus, 6.0 + lerp(2.8, 0.0, clamp((tau - 7.0) / 1.0, 0, 1)));
            gl.uniform1f(uStrand.uDof, 1.0);
            gl.uniform1f(uStrand.uDolly, dolly * 0.35);
            gl.uniform1f(uStrand.uYaw, 0.0);
            gl.uniform2f(uStrand.uOrigin, brushOxTrack(tau), brushOyTrack(tau));
            gl.uniform1f(uStrand.uLen, 1.3 * fanLenScale);
            gl.uniform1f(uStrand.uSpread, brushSpreadTrack(tau) * fanSpreadScale);
            gl.uniform1f(uStrand.uWaveAmp, 0.08);
            gl.uniform1f(uStrand.uDroop, brushDroopTrack(tau));
            gl.uniform1f(uStrand.uCurl, 0.18);
            gl.uniform1f(uStrand.uWallX, w2XTrack(tau));
            gl.uniform1f(uStrand.uWallDim, clamp((tau - 8.5) / 0.55, 0, 1));
            gl.drawArraysInstanced(gl.TRIANGLE_STRIP, 0, 194, 460);
          }

          const bmAlpha = beamAlphaTrack(tau);
          if (bmAlpha > 0.01) {
            const hg = beamHourglassTrack(tau);
            const tb = beamTubeTrack(tau);
            gl.uniform1i(uStrand.uMode, 1);
            gl.uniform1f(uStrand.uCount, 250.0);
            gl.uniform1f(uStrand.uReveal, beamRevealTrack(tau));
            gl.uniform1f(uStrand.uAlpha, bmAlpha * 0.9);
            gl.uniform1f(uStrand.uWidth, lerp(2.2, 3.6 * 0.8, hg));
            gl.uniform1f(uStrand.uFocus, beamDofFocusTrack(tau));
            gl.uniform1f(uStrand.uDof, 0.85);
            gl.uniform2f(uStrand.uOrigin, beamOxTrack(tau), portrait ? 0.38 : 0.5);
            gl.uniform1f(uStrand.uRoll, beamRollTrack(tau));
            gl.uniform1f(uStrand.uHourglass, hg);
            gl.uniform1f(uStrand.uTwist, beamTwistTrack(tau));
            gl.uniform1f(uStrand.uRingR, beamRingTrack(tau) * (portrait ? 0.7 : 1.0));
            gl.uniform1f(uStrand.uTube, tb);
            gl.uniform1f(uStrand.uTubeScale, beamScaleTrack(tau) * (portrait ? 0.68 : 1.0));
            gl.uniform1f(uStrand.uTubeZ, beamZTrack(tau));
            gl.uniform1f(uStrand.uTubeDriftX, beamDriftXTrack(tau));
            gl.uniform1f(uStrand.uTubeTiltX, beamTiltXTrack(tau));
            gl.drawArraysInstanced(gl.TRIANGLE_STRIP, 0, 194, 250);
          }

          const irAlpha = irisAlphaTrack(tau);
          if (irAlpha > 0.01) {
            gl.uniform1i(uStrand.uMode, 2);
            gl.uniform1f(uStrand.uCount, 720.0);
            gl.uniform1f(uStrand.uReveal, 1.0);
            gl.uniform1f(uStrand.uAlpha, irAlpha * 0.75);
            gl.uniform1f(uStrand.uWidth, 1.5);
            gl.uniform1f(uStrand.uFocus, 6.0);
            gl.uniform1f(uStrand.uDof, 0.4);
            gl.uniform2f(uStrand.uOrigin, 0.5, irisYTrack(tau));
            gl.uniform1f(uStrand.uIrisIn, irisInnerTrack(tau) * (portrait ? 0.72 : 1.0));
            gl.uniform1f(uStrand.uIrisOut, irisOuterTrack(tau) * (portrait ? 0.72 : 1.0));
            gl.uniform1f(uStrand.uIrisTilt, irisTiltTrack(tau));
            gl.drawArraysInstanced(gl.TRIANGLE_STRIP, 0, 194, 720);
          }

          gl.useProgram(progPoint);
          gl.uniform2f(uPt.uRes, width, height);
          gl.uniform1f(uPt.uDpr, dpr);
          gl.uniform1f(uPt.uTime, elapsed);

          const wg = Math.max(wallGlowTrack(tau), w2GlowTrack(tau));
          if (wg > 0.01) {
            gl.bindVertexArray(ptWallVAO);
            gl.uniform1i(uPt.uKind, 0);
            gl.uniform1f(uPt.uWallX, tau > 8.4 ? w2XTrack(tau) : wallXTrack(tau));
            gl.uniform1f(uPt.uAlpha, wg * 0.85);
            gl.drawArrays(gl.POINTS, 0, 300);
          }

          const bokehA = (reducedMotion ? 1.0 : clamp((introT - 0.9) / 0.9, 0, 1)) * (1.0 - clamp((tau - 3.3) / 1.3, 0, 1));
          if (bokehA > 0.01) {
            gl.bindVertexArray(ptBokehVAO);
            gl.uniform1i(uPt.uKind, 1);
            gl.uniform1f(uPt.uAlpha, bokehA);
            gl.drawArrays(gl.POINTS, 0, 30);
          }

          gl.disable(gl.BLEND);
          gl.useProgram(progBlur);
          gl.bindVertexArray(quadVAO);

          gl.bindFramebuffer(gl.FRAMEBUFFER, qFBO1.fb);
          gl.viewport(0, 0, qFBO1.w, qFBO1.h);
          gl.bindTexture(gl.TEXTURE_2D, sceneFBO.tex);
          gl.uniform1i(uBlur.uTex, 0);
          gl.uniform2f(uBlur.uDir, 1.0 / qFBO1.w, 0.0);
          gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);

          gl.bindFramebuffer(gl.FRAMEBUFFER, qFBO2.fb);
          gl.bindTexture(gl.TEXTURE_2D, qFBO1.tex);
          gl.uniform2f(uBlur.uDir, 0.0, 1.0 / qFBO2.h);
          gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);

          gl.bindFramebuffer(gl.FRAMEBUFFER, eFBO1.fb);
          gl.viewport(0, 0, eFBO1.w, eFBO1.h);
          gl.bindTexture(gl.TEXTURE_2D, qFBO2.tex);
          gl.uniform2f(uBlur.uDir, 1.0 / eFBO1.w, 0.0);
          gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);

          gl.bindFramebuffer(gl.FRAMEBUFFER, eFBO2.fb);
          gl.bindTexture(gl.TEXTURE_2D, eFBO1.tex);
          gl.uniform2f(uBlur.uDir, 0.0, 1.0 / eFBO2.h);
          gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);

          gl.bindFramebuffer(gl.FRAMEBUFFER, null);
          gl.viewport(0, 0, width, height);
          gl.useProgram(progComp);
          gl.activeTexture(gl.TEXTURE0);
          gl.bindTexture(gl.TEXTURE_2D, sceneFBO.tex);
          gl.uniform1i(uComp.uSharp, 0);
          gl.activeTexture(gl.TEXTURE1);
          gl.bindTexture(gl.TEXTURE_2D, qFBO2.tex);
          gl.uniform1i(uComp.uBlurQ, 1);
          gl.activeTexture(gl.TEXTURE2);
          gl.bindTexture(gl.TEXTURE_2D, eFBO2.tex);
          gl.uniform1i(uComp.uBlurE, 2);
          gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
          gl.activeTexture(gl.TEXTURE0);
        }

        requestAnimationFrame(frame);
      }

      requestAnimationFrame(frame);
    })();
  </script>
</body>
</html>
