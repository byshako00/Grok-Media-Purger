# Grok Media Auto-Deleter

This script is a simple JavaScript automation tool designed to automatically delete media files on Grok. It automates the clicking process for **"Delete"** and **"Confirm"** buttons, saving you from manual work.

---

## 🚀 How to Use

1. Open Grok in your desktop browser.
2. Go to the media or history section where you want to delete items.
3. Right-click anywhere on the page and select **Inspect**  
   *(or press `F12`)*
4. Navigate to the **Console** tab.
5. Paste the script below into the console.
6. Press `Enter` to start the automation.

---

## 📜 Script

```javascript
(async () => {
  const wait = (ms) => new Promise(r => setTimeout(r, ms));

  while (true) {

    // All delete buttons
    const deleteBtns = [...document.querySelectorAll('button')]
      .filter(btn =>
        btn.innerText?.match(/delete|sil|remove/i) ||
        btn.getAttribute('aria-label')?.match(/delete/i)
      );

    if (!deleteBtns.length) {
      console.log("No media found to delete");
      break;
    }

    // Click first delete
    deleteBtns[0].click();
    console.log("First delete clicked");

    await wait(1200);

    // Icon-style delete confirmation
    const iconConfirm = [...document.querySelectorAll('button')]
      .find(btn =>
        btn.getAttribute('aria-label') === 'Delete'
      );

    // Video popup confirmation
    const popupButtons = [...document.querySelectorAll('button, div')]
      .filter(el =>
        el.innerText &&
        /delete|confirm|yes|bəli/i.test(el.innerText)
      );

    const popupConfirm = popupButtons[popupButtons.length - 1];

    // Check for icon confirmation first
    if (iconConfirm) {
      iconConfirm.click();
      console.log("Icon confirmation clicked");
    }
    // Then check for popup confirmation
    else if (popupConfirm) {
      popupConfirm.click();
      console.log("Popup confirmation clicked");
    }

    await wait(2200);
  }
})();
```

# ⚠️ Disclaimer

This project is provided for educational and personal automation purposes only.

By using this script, you acknowledge that:

- You are responsible for your own actions and account activity.
- The script may stop working if Grok updates its interface or functionality.
- Excessive automation may violate platform terms of service.
- The author is not responsible for:
  - Account restrictions
  - Data loss
  - Unexpected behavior
  - Any damages caused by using this script

Use at your own risk.
