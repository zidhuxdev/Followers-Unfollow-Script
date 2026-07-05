## Instagram Mass Remove Followers (2026)

Ultra aggressive Instagram followers remover script.

### How to Use:
1. Go to **your profile** → Click **Followers**
2. Open browser console (`F12` → Console tab)
3. Paste the script below and press `Enter`

### Script:

```javascript
(async () => {
    console.clear();
    
    console.log("%c╔══════════════════════════════════════════════════════════════╗", "color: #ff00ff; font-size: 14px");
    console.log("%c║     INSTAGRAM MASS REMOVE FOLLOWERS v2026 - FIXED       ║", "color: #ff00ff; font-size: 14px");
    console.log("%c╚══════════════════════════════════════════════════════════════╝", "color: #ff00ff; font-size: 14px");

    let count = 0;
    let startTime = Date.now();

    const log = (msg, color = "#fff") => {
        console.log(`%c[${new Date().toLocaleTimeString()}] ${msg}`, `color: ${color}; font-family: monospace;`);
    };

    log("🚀 Smart Remove Followers Started...", "#00ff00");

    while (true) {
        let buttons = Array.from(document.querySelectorAll('button'))
            .filter(btn => {
                const text = btn.textContent.trim();
                const aria = btn.getAttribute('aria-label') || '';
                return (
                    text === "Remove" ||
                    text.toLowerCase() === "remove" ||
                    aria.toLowerCase().includes("remove") ||
                    btn.innerHTML.includes("Remove")
                );
            });

        if (buttons.length === 0) {
            buttons = Array.from(document.querySelectorAll('div[role="button"], button'))
                .filter(el => (el.textContent || '').trim() === "Remove");
        }

        if (buttons.length === 0) {
            log("📜 No Remove buttons detected → Scrolling...", "#ffff00");
            window.scrollBy(0, 1800);
            await new Promise(r => setTimeout(r, 1200));
            continue;
        }

        log(`🔥 Found ${buttons.length} Remove buttons!`, "#ff00ff");

        for (const btn of buttons) {
            btn.scrollIntoView({ behavior: "instant", block: "center" });
            await new Promise(r => setTimeout(r, 320));
            
            btn.click();
            log("👆 Clicked Remove button", "#ff8800");
            
            await new Promise(r => setTimeout(r, 650));

            const confirmBtn = Array.from(document.querySelectorAll('button'))
                .find(b => b.textContent.trim() === "Remove");

            if (confirmBtn) {
                confirmBtn.click();
                count++;
                const elapsed = ((Date.now() - startTime) / 1000).toFixed(1);
                log(`💥 REMOVED FOLLOWER #${count} | Time: ${elapsed}s`, "#00ff00");
            }

            await new Promise(r => setTimeout(r, 500 + Math.random() * 300));
        }

        window.scrollBy(0, 2400);
        await new Promise(r => setTimeout(r, 1600));
    }
})();
