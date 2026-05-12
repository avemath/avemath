# Avery Matherne

Computer Engineering graduate from LSU, starting an M.S. in Electrical and Computer Engineering with a focus on communications engineering and DSP. Also work as an oil and gas land agent -- which is why one of my larger projects is a land research tool I built for my own use.

---

## Projects

### [Landspace](https://github.com/avemath/landspace)
Desktop and web application for oil and gas land research. Electron shell wrapping a Vite + React frontend, with Leaflet + leaflet-draw for parcel polygon mapping on satellite imagery. Structured runsheet import from Excel/CSV files, a chain-of-title graph, courthouse instrument records, and an AI title assistant (Groq/Llama 3.3) that takes the actual parcel data as context. Cloud sync via Supabase. Also includes a landowner pipeline tracker with sentiment/budget fields, a metes-and-bounds description builder, fraction calculator for mineral interest arithmetic, and export to KML, CSV, and PDF.

### [Grace Mae Alterations](https://github.com/avemath/gracemaealterations)
Marketing website for a bridal and formalwear tailoring business in Pittsburgh. Next.js 14 App Router with Sanity v3 as the headless CMS — all page content is editable through an embedded Studio at `/studio` without touching code. Service-specific inquiry forms (bridal, tailoring, custom work) with photo attachment support. Resend handles transactional email: formatted notification to the business and a confirmation to the client with service-specific prep instructions. Framer Motion page transitions, scroll-triggered reveals, before/after image slider for portfolio transformations, and a lightbox gallery. Deployed on Vercel with full SEO — JSON-LD LocalBusiness structured data, OG image, sitemap.

### [RAMpage](https://github.com/avemath/RAMpage)
30 lb combat robot built for the Bengal Bot competition. Dual-controller architecture: a Raspberry Pi 4B handles video streaming over UDP using Picamera2 and OpenCV, with adaptive JPEG quality stepping to stay within UDP packet limits. A Raspberry Pi Pico W runs the weapon system — reads FlySky RC PWM signals via interrupt handlers on CH5/CH6, sequences two solenoid valves (main reservoir relay + piston relay) to fire the pneumatic plow, enforces a 17-activation hard limit with 500 ms cooldown, and triggers an emergency stop on kill switch or signal loss.

### [V2V BSM OFDM](https://github.com/avemath/v2v-bsm-ofdm)
Vehicle-to-vehicle communications system implemented in MATLAB over ADALM-PLUTO SDRs. Implements the 802.11p PHY layer: 64-subcarrier OFDM at 10 MHz with a 16-sample cyclic prefix, 4 pilot subcarriers, and a K=7 r=1/2 convolutional code with Viterbi decoding. BSM payloads encode vehicle ID, velocity, acceleration, and position in a SAE J2735-style scaled-integer format. The receiver chain does RRC matched filtering, cross-correlation packet detection with predicted-peak augmentation, tau-sweep timing recovery, CFO estimation from PRE phase increments, linear-phase TRAIN fitting with polarity correction, a Costas PLL, and MMSE equalization using the OFDM preamble channel estimate. Outputs a collision avoidance decision from decoded TTC between two vehicles.

### [LED Audio Spectrum Analyzer](https://github.com/avemath/led-audio-spectrum)
ESP32 firmware driving a 16×16 WS2812B LED matrix as an audio-reactive spectrum analyzer. 128-point FFT at 10 kHz sampling with a Hamming window, mapped to 16 logarithmically-spaced frequency bands. AGC with asymmetric attack/decay rates keeps the display calibrated across quiet and loud sources. Silence detection uses an adaptive noise baseline with hysteresis and a debounce counter — quiet conditions fall back to a radial breathing idle glow. Serpentine column LED addressing, peak-hold dots, and a scrolling 5×7 font intro on boot.

---

## Uses

**Languages:** Python, MATLAB, C/C++, JavaScript, TypeScript, MicroPython  
**Embedded / Hardware:** ESP32, Raspberry Pi 4B, Raspberry Pi Pico W, WS2812B LED matrices, ADALM-PLUTO SDR, FlySky RC systems, pneumatic solenoid control  
**DSP / Comms:** OFDM, convolutional coding, Viterbi decoding, MMSE equalization, CFO estimation, PLL, FFT, RRC filtering, 802.11p  
**Web / App:** React, Next.js, Vite, Electron, Tailwind CSS, Framer Motion  
**Data / Backend:** Supabase, Sanity CMS, Resend, Vercel serverless functions  
**Tools:** Git, Leaflet, OpenCV, FastLED, ArduinoFFT, MATLAB Comm Toolbox

---

## Connect

- Email: averymatherne@gmail.com
- LinkedIn: [linkedin.com/in/avery-matherne](https://linkedin.com/in/avery-matherne)
