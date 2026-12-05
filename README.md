<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ATELIER CLINIQUE — Hyperframes Spatial Experience</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap"
    rel="stylesheet"
  />
  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js",
        "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.169.0/examples/jsm/"
      }
    }
  </script>
  <style>
    :root {
      --bg-linen: #efeae2;
      --bg-sand: #e2d9cc;
      --ink-primary: #1a1715;
      --ink-secondary: #575048;
      --ink-muted: #847b70;
      --accent-brass: #a8875b;
      --accent-brass-deep: #8b6c43;
      --surface-glass: rgba(250, 247, 242, 0.74);
      --surface-glass-strong: rgba(252, 250, 246, 0.92);
      --border-hairline: rgba(26, 23, 21, 0.12);
      --font-serif: "Cormorant Garamond", Georgia, serif;
      --font-sans: "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, sans-serif;
    }

    *,
    *::before,
    *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html,
    body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: var(--bg-linen);
      color: var(--ink-primary);
      font-family: var(--font-sans);
      -webkit-font-smoothing: antialiased;
      user-select: none;
    }

    button,
    input,
    select {
      font-family: inherit;
      color: inherit;
    }

    button:focus-visible,
    input:focus-visible,
    select:focus-visible {
      outline: 2px solid var(--accent-brass-deep);
      outline-offset: 2px;
    }

    #canvas-container {
      position: fixed;
      inset: 0;
      z-index: 1;
    }

    #canvas-container canvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
    }

    /* Subtle Editorial Film Grain Overlay */
    .grain-overlay {
      position: fixed;
      inset: 0;
      z-index: 2;
      pointer-events: none;
      opacity: 0.035;
      background-image: radial-gradient(#1a1715 0.75px, transparent 0.75px);
      background-size: 4px 4px;
    }

    /* Preloader */
    #preloader {
      position: fixed;
      inset: 0;
      z-index: 100;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 14px;
      background: var(--bg-linen);
      transition: opacity 0.6s ease, visibility 0.6s ease;
    }

    #preloader.is-hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .preloader-brand {
      font-family: var(--font-serif);
      font-size: clamp(1.6rem, 3vw, 2.4rem);
      letter-spacing: 0.24em;
      text-transform: uppercase;
    }

    .preloader-track {
      width: 180px;
      height: 1.5px;
      background: rgba(26, 23, 21, 0.14);
    }

    .preloader-bar {
      width: 0%;
      height: 100%;
      background: var(--accent-brass);
      transition: width 0.25s ease;
    }

    /* Top Minimal HUD */
    .topbar {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 20;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 28px;
      pointer-events: none;
    }

    .topbar > * {
      pointer-events: auto;
    }

    .brand-mark {
      display: flex;
      align-items: baseline;
      gap: 12px;
      background: none;
      border: none;
      cursor: pointer;
      text-align: left;
    }

    .brand-title {
      font-family: var(--font-serif);
      font-size: 1.25rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      font-weight: 600;
    }

    .brand-frame-counter {
      font-size: 0.7rem;
      letter-spacing: 0.16em;
      color: var(--accent-brass-deep);
      font-weight: 600;
    }

    .topbar-controls {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .pill-btn {
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid var(--border-hairline);
      background: var(--surface-glass);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      font-size: 0.74rem;
      font-weight: 500;
      letter-spacing: 0.03em;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .pill-btn:hover {
      background: var(--surface-glass-strong);
      border-color: var(--accent-brass);
    }

    .pill-btn.is-primary {
      background: var(--ink-primary);
      color: #faf7f2;
      border-color: var(--ink-primary);
    }

    /* Hyperframes Timeline Scrubber (Right Rail) */
    .timeline-rail {
      position: fixed;
      right: 26px;
      top: 50%;
      transform: translateY(-50%);
      z-index: 20;
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 14px;
    }

    .timeline-step {
      display: flex;
      align-items: center;
      gap: 10px;
      background: none;
      border: none;
      cursor: pointer;
      padding: 4px 0;
      opacity: 0.45;
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    .timeline-step:hover,
    .timeline-step.is-active {
      opacity: 1;
      transform: translateX(-3px);
    }

    .timeline-label {
      font-size: 0.66rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      font-weight: 600;
      color: var(--ink-primary);
    }

    .timeline-tick {
      width: 18px;
      height: 1.5px;
      background: var(--ink-primary);
      transition: width 0.25s ease, background-color 0.25s ease;
    }

    .timeline-step.is-active .timeline-tick {
      width: 32px;
      background: var(--accent-brass-deep);
    }

    /* Editorial Chapter Stage (Bottom-Left Synced Storyboard) */
    .chapter-stage {
      position: fixed;
      left: 28px;
      bottom: 28px;
      z-index: 15;
      max-width: 490px;
      pointer-events: none;
    }

    .chapter-card {
      pointer-events: auto;
      background: var(--surface-glass);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--border-hairline);
      border-radius: 18px;
      padding: 20px 22px;
      box-shadow: 0 20px 50px rgba(26, 23, 21, 0.08);
      transition: opacity 0.35s ease, transform 0.35s ease;
    }

    .chapter-kicker {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.66rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--accent-brass-deep);
      font-weight: 600;
      margin-bottom: 8px;
    }

    .chapter-title {
      font-family: var(--font-serif);
      font-size: clamp(1.75rem, 3.2vw, 2.55rem);
      font-weight: 500;
      line-height: 1.04;
      margin-bottom: 10px;
    }

    .chapter-desc {
      font-size: 0.82rem;
      line-height: 1.55;
      color: var(--ink-secondary);
      margin-bottom: 16px;
    }

    .chapter-actions {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .scroll-cue {
      position: fixed;
      bottom: 28px;
      right: 28px;
      z-index: 15;
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.68rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--ink-secondary);
      background: var(--surface-glass);
      backdrop-filter: blur(12px);
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid var(--border-hairline);
    }

    .scroll-progress-pill {
      width: 44px;
      height: 2px;
      background: rgba(26, 23, 21, 0.14);
      overflow: hidden;
    }

    .scroll-progress-fill {
      width: 0%;
      height: 100%;
      background: var(--accent-brass-deep);
    }

    /* Projected 3D Hotspots */
    #hotspots-layer {
      position: fixed;
      inset: 0;
      z-index: 10;
      pointer-events
