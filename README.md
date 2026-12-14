# modal
Modal using only HTML, CSS, and JS

## SRC

``` html
<!DOCTYPE html>
<html lang="en-US">
<head>
  <meta charset="UTF-8">
  <title>Reusable Custom Alert Modal</title>
  <style>
    dialog {
      border: none;
      border-radius: 8px;
      padding: 24px;
      max-width: 400px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
      font-family: system-ui, sans-serif;
    }

    dialog::backdrop {
      background: rgba(0, 0, 0, 0.5);
    }

    .modal-content {
      margin: 0;
      line-height: 1.5;
    }

    .modal-actions {
      margin-top: 20px;
      text-align: right;
    }

    button {
      padding: 8px 16px;
      border: none;
      border-radius: 4px;
      background: #0066cc;
      color: white;
      cursor: pointer;
    }

    button:hover {
      background: #0052a3;
    }
  </style>
</head>
<body>

  <!-- Example buttons triggering different alerts -->
  <button id="btnWork">View My Work</button>
  <button id="btnDocs">Read Docs</button>
  <button id="btnPlain">Plain Message</button>

  <!-- Single Reusable Modal Structure -->
  <dialog id="customAlertModal">
    <p class="modal-content">
      <span id="modalMessage"></span>
      <a id="modalLink" target="_blank" rel="noopener noreferrer"></a>
    </p>
    <div class="modal-actions">
      <button id="closeModalBtn">Close</button>
    </div>
  </dialog>

  <script>
    const customAlertModal = document.getElementById('customAlertModal');
    const modalMessage = document.getElementById('modalMessage');
    const modalLink = document.getElementById('modalLink');
    const closeModalBtn = document.getElementById('closeModalBtn');

    /**
     * Displays a reusable modal alert with an optional clickable link.
     * @param {string} message - The main text message.
     * @param {string} [url] - Optional URL to open in a new tab.
     * @param {string} [linkText] - Optional custom label for the link (defaults to the URL).
     */
    function showCustomAlert(message, url = '', linkText = '') {
      modalMessage.textContent = url ? `${message} ` : message;

      if (url) {
        modalLink.href = url;
        modalLink.textContent = linkText || url;
        modalLink.style.display = 'inline';
      } else {
        modalLink.removeAttribute('href');
        modalLink.textContent = '';
        modalLink.style.display = 'none';
      }

      customAlertModal.showModal();
    }

    function closeCustomAlert() {
      customAlertModal.close();
    }

    // Modal closing events
    closeModalBtn.addEventListener('click', closeCustomAlert);
    customAlertModal.addEventListener('click', (event) => {
      if (event.target === customAlertModal) {
        closeCustomAlert();
      }
    });

    // Usage examples
    document.getElementById('btnWork').addEventListener('click', () => {
      showCustomAlert('Meet my work 👉', 'https://crud-bmvc.com');
    });

    document.getElementById('btnDocs').addEventListener('click', () => {
      showCustomAlert('Check out the', 'https://developer.mozilla.org', 'MDN Web Docs');
    });

    document.getElementById('btnPlain').addEventListener('click', () => {
      showCustomAlert('Operation completed successfully!');
    });
  </script>

</body>
</html>
```
