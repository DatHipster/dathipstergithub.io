<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Tarot + Contact</title>

  <!-- EmailJS browser SDK (CDN). You'll put your IDs below. -->
  <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>

  <style>
    /* Clean, centered layout with white background */
    :root { --accent:#222; --muted:#666; --btn-bg:#111; --btn-color:#fff; --radius:8px; }
    html,body { height:100%; margin:0; background:#fff; font-family:Inter,system-ui,Segoe UI,Arial; color:var(--accent); }
    .wrap { min-height:100vh; display:flex; align-items:center; justify-content:center; padding:24px; box-sizing:border-box; }
    .card { text-align:center; max-width:900px; width:100%; }
    img#centerImage { max-width:60vmin; width:320px; height:auto; display:block; margin:0 auto; }
    .buttons { margin-top:18px; display:flex; gap:12px; justify-content:center; }
    button { border:0; padding:10px 18px; border-radius:10px; cursor:pointer; font-weight:600; }
    #contactBtn { background:#fff; border:2px solid var(--btn-bg); color:var(--btn-bg); }
    #readingBtn { background:var(--btn-bg); color:var(--btn-color); }
    .result { margin-top:18px; min-height:40px; padding:12px; border-radius:10px; background:#fbfbfb; border:1px solid #eee; max-width:720px; margin-left:auto; margin-right:auto; }

    /* Modal (simple) */
    .modal { position:fixed; inset:0; display:none; align-items:center; justify-content:center; background:rgba(0,0,0,0.35); }
    .modal.open { display:flex; }
    .pane { background:#fff; border-radius:12px; padding:18px; width:320px; box-shadow:0 12px 30px rgba(0,0,0,0.12); }
    .pane h2 { margin:0 0 12px 0; font-size:18px; }
    .pane label { display:block; font-size:13px; margin:8px 0 4px; color:var(--muted); }
    .pane input[type="text"], .pane input[type="email"], .pane textarea {
      width:100%; padding:8px 10px; border-radius:8px; border:1px solid #e6e6e6; box-sizing:border-box;
    }
    .pane textarea { min-height:80px; resize:vertical; }
    .pane .row { display:flex; gap:8px; }
    .pane .row input { flex:1; }
    .pane .actions { margin-top:12px; display:flex; gap:8px; justify-content:flex-end; }
    .small { font-size:13px; color:var(--muted); margin-top:8px; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card" role="main">
      <!-- Replace the src with your transparent PNG link -->
      <img id="centerImage" src="PUT_YOUR_PNG_LINK_HERE.png" alt="Center image (replace link)">

      <div class="buttons" aria-hidden="false">
        <button id="contactBtn" type="button">Contact</button>
        <button id="readingBtn" type="button">Reading</button>
      </div>

      <div id="result" class="result" aria-live="polite">Click “Reading” to get a random Major Arcana reading.</div>
    </div>
  </div>

  <!-- Contact Modal -->
  <div id="contactModal" class="modal" aria-hidden="true" role="dialog" aria-label="Contact form">
    <div class="pane" role="document">
      <button id="closeModal" style="float:right;background:none;border:none;font-size:18px;cursor:pointer;">✕</button>
      <h2>Contact / Lead</h2>

      <!-- The form fields MUST match the EmailJS template variables you create (explained below) -->
      <form id="contact-form">
        <div class="row">
          <div style="flex:1">
            <label for="first_name">First name</label>
            <input id="first_name" name="first_name" type="text" required>
          </div>
          <div style="flex:1">
            <label for="last_name">Last name</label>
            <input id="last_name" name="last_name" type="text">
          </div>
        </div>

        <label for="reply_email">Email</label>
        <input id="reply_email" name="reply_email" type="email" required>

        <label for="reason">Reason for inquiry</label>
        <textarea id="reason" name="reason" placeholder="Tell us why you're contacting..." required></textarea>

        <!-- optional hidden value you may use in your template -->
        <input type="hidden" name="site" value="Simple Tarot Site">

        <div class="actions">
          <button type="button" id="cancelBtn">Cancel</button>
          <button type="submit" id="sendBtn" style="background:#111;color:#fff;padding:8px 12px;border-radius:8px;">Send</button>
        </div>
        <div id="formStatus" class="small"></div>
      </form>
    </div>
  </div>

  <script>
    /***********************
     * === EMAILJS setup ===
     *
     * Replace these placeholders with values from your EmailJS dashboard:
     *   - USER_ID:   emailjs.init('YOUR_USER_ID');
     *   - SERVICE_ID: first arg to sendForm(...)
     *   - TEMPLATE_ID: second arg to sendForm(...)
     *
     * See step-by-step instructions after the code block.
     ************************/
    (function(){
      // put your EmailJS public user id here (from your dashboard)
      emailjs.init('YOUR_USER_ID'); // <-- REPLACE THIS
    })();

    // Modal show/hide
    const contactBtn = document.getElementById('contactBtn');
    const contactModal = document.getElementById('contactModal');
    const closeModal = document.getElementById('closeModal');
    const cancelBtn = document.getElementById('cancelBtn');

    function openModal(){
      contactModal.classList.add('open');
      contactModal.setAttribute('aria-hidden','false');
      document.getElementById('first_name').focus();
    }
    function closeModalFn(){
      contactModal.classList.remove('open');
      contactModal.setAttribute('aria-hidden','true');
    }
    contactBtn.addEventListener('click', openModal);
    closeModal.addEventListener('click', closeModalFn);
    cancelBtn.addEventListener('click', closeModalFn);

    // FORM: send via EmailJS
    const form = document.getElementById('contact-form');
    const status = document.getElementById('formStatus');

    form.addEventListener('submit', function(e){
      e.preventDefault();
      status.textContent = 'Sending…';

      // NOTE: replace SERVICE_ID and TEMPLATE_ID with your EmailJS values.
      emailjs.sendForm('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', this)
        .then(function(response) {
          status.textContent = 'Thanks — message sent!';
          form.reset();
          setTimeout(closeModalFn, 1200);
        }, function(err) {
          console.error('Email send error:', err);
          status.textContent = 'Sorry — failed to send. Try again later.';
        });
    });

    /***********************
     * === TAROT reading ===
     * An array of the 22 Major Arcana and a short one-line reading.
     * You can edit or expand these lines.
     ************************/
    const cards = [
      "The Fool","The Magician","The High Priestess","The Empress","The Emperor",
      "The Hierophant","The Lovers","The Chariot","Strength","The Hermit",
      "Wheel of Fortune","Justice","The Hanged Man","Death","Temperance",
      "The Devil","The Tower","The Star","The Moon","The Sun","Judgement","The World"
    ];

    const meanings = {
      "The Fool":"A fresh start — step forward with faith and curiosity.",
      "The Magician":"You have the tools to make things happen — act with intention.",
      "The High Priestess":"Trust your intuition; answers are within.",
      "The Empress":"Creativity and nurturing energy — grow what matters.",
      "The Emperor":"Structure, authority, and leadership — organize and protect.",
      "The Hierophant":"Tradition, learning, or a trusted mentor guides you.",
      "The Lovers":"A meaningful choice or partnership — align with your values.",
      "The Chariot":"Momentum and focus — steer toward your goal.",
      "Strength":"Courage with compassion — inner power wins.",
      "The Hermit":"A pause for reflection will give you clarity.",
      "Wheel of Fortune":"Change is coming — cycles turn, so adapt.",
      "Justice":"Fairness and clarity — take responsibility and seek balance.",
      "The Hanged Man":"A different perspective is needed; pause and see anew.",
      "Death":"A necessary ending that clears the way for something new.",
      "Temperance":"Moderation, blending opposites — find the middle path.",
      "The Devil":"Recognize unhealthy patterns and reclaim your power.",
      "The Tower":"Sudden shift — truth breaks what was unstable.",
      "The Star":"Hope, healing, and renewed faith — the future brightens.",
      "The Moon":"Unseen forces, dreams, or confusion — trust instincts, be cautious.",
      "The Sun":"Joy, success, and clarity — celebrate your progress.",
      "Judgement":"An awakening or decision that leads to transformation.",
      "The World":"Completion and wholeness — a cycle is successfully finished."
    };

    const readingBtn = document.getElementById('readingBtn');
    const result = document.getElementById('result');

    readingBtn.addEventListener('click', function(){
      const i = Math.floor(Math.random() * cards.length);
      const name = cards[i];
      const text = meanings[name] || "A message appears.";
      // simple display
      result.innerHTML = `<strong>${name}</strong><div style="margin-top:8px;">${text}</div>`;
    });

    // Accessibility: close modal with ESC
    document.addEventListener('keydown', (e)=> {
      if (e.key === 'Escape' && contactModal.classList.contains('open')) closeModalFn();
    });
  </script>
</body>
</html>
# dathipstergithub.io
