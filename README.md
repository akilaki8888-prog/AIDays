/* ==============================
   GREY BIRDS — FUTURISTIC LOGIN
   ============================== */

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    min-height: 100vh;
    font-family: Arial, Helvetica, sans-serif;
    background:
        radial-gradient(circle at 50% 15%, #27364b 0%, #111821 30%, #05070a 75%);
    color: white;
    overflow: hidden;
}

/* Background glow */

body::before {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    background:
        linear-gradient(
            90deg,
            transparent 0%,
            rgba(120, 160, 255, 0.04) 50%,
            transparent 100%
        );
}

/* Login screen */

.auth-screen {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
}

/* Login card */

.auth-card {
    width: 430px;
    padding: 40px;
    border-radius: 28px;

    background:
        linear-gradient(
            145deg,
            rgba(35, 43, 54, 0.92),
            rgba(12, 16, 22, 0.96)
        );

    border: 1px solid rgba(170, 190, 220, 0.3);

    box-shadow:
        0 30px 80px rgba(0, 0, 0, 0.8),
        inset 0 1px 0 rgba(255,255,255,0.08);

    backdrop-filter: blur(25px);

    position: relative;
    z-index: 2;
}

/* Bird logo */

.bird-logo {
    text-align: center;
    font-size: 75px;
    margin-bottom: 15px;

    filter:
        drop-shadow(0 0 8px #9bb8ff)
        drop-shadow(0 0 30px rgba(120,160,255,.5));
}

/* Blue line */

.orb {
    width: 80%;
    height: 2px;

    margin: 0 auto 30px;

    background: #a8c2ff;

    box-shadow:
        0 0 10px #9ab5ff,
        0 0 30px #6e91ff;
}

/* Input fields */

.field {
    display: flex;
    align-items: center;

    height: 58px;

    margin-bottom: 15px;

    padding: 0 16px;

    border-radius: 16px;

    background:
        rgba(10, 14, 20, 0.8);

    border: 1px solid rgba(150,170,200,.35);

    transition: .25s;
}

.field:focus-within {
    border-color: #9eb8ff;

    box-shadow:
        0 0 15px rgba(120,160,255,.3);
}

.field span {
    margin-right: 12px;
    opacity: .7;
}

.field input {
    flex: 1;

    height: 100%;

    border: none;
    outline: none;

    background: transparent;

    color: white;

    font-size: 16px;
}

.field input::placeholder {
    color: #8994a3;
}

/* Password eye */

.field button {
    border: none;
    background: transparent;

    color: #9daabd;

    cursor: pointer;
}

/* Main button */

.glow-button {
    width: 100%;

    padding: 16px;

    margin-top: 5px;

    border: none;

    border-radius: 16px;

    background:
        linear-gradient(
            120deg,
            #eef3ff,
            #819eff
        );

    color: #080d15;

    font-weight: 900;

    letter-spacing: 3px;

    cursor: pointer;

    box-shadow:
        0 8px 30px rgba(120,150,255,.35);

    transition: .2s;
}

.glow-button:hover {
    transform: translateY(-2px);

    box-shadow:
        0 12px 40px rgba(120,160,255,.6);
}

.glow-button:active {
    transform: scale(.98);
}

/* Create account button */

.ghost-button {
    width: 100%;

    margin-top: 12px;

    padding: 14px;

    border-radius: 16px;

    background: rgba(255,255,255,./* ==============================
   GREY BIRDS — FUTURISTIC LOGIN
   ============================== */

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    min-height: 100vh;
    font-family: Arial, Helvetica, sans-serif;
    background:
        radial-gradient(circle at 50% 15%, #27364b 0%, #111821 30%, #05070a 75%);
    color: white;
    overflow: hidden;
}

/* Background glow */

body::before {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    background:
        linear-gradient(
            90deg,
            transparent 0%,
            rgba(120, 160, 255, 0.04) 50%,
            transparent 100%
        );
}

/* Login screen
