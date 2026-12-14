# modal
Modal using only HTML, CSS, and JS

## SRC

``` html
<!DOCTYPE html>
<html lang="en-US">
<head>
  <meta charset="UTF-8">
  <title>Simple Modal</title>
  <style>
    /* Modal box styling */
    dialog {
      border: none;
      border-radius: 8px;
      padding: 24px;
      max-width: 400px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
      font-family: system-ui, sans-serif;
    }

    /* Darkened background behind the modal */
    dialog::backdrop {
      background: rgba(0, 0, 0, 0.5);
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

  <!-- Example button to trigger the modal -->
  <button id="openModalBtn">View my work</button>

  <!-- Modal Structure -->
  <dialog id="workModal">
    <p>
      Meet my work 👉 
      <a href="https://crud-bmvc.com" target="_blank" rel="noopener noreferrer">
        https://crud-bmvc.com
      </a>
    </p>
    <div class="modal-actions">
      <button id="closeModalBtn">Close</button>
    </div>
  </dialog>

  <script>
    const workModal = document.getElementById('workModal');
    const openModalBtn = document.getElementById('openModalBtn');
    const closeModalBtn = document.getElementById('closeModalBtn');

    function openModal() {
      workModal.showModal();
    }

    function closeModal() {
      workModal.close();
    }

    // Opens the modal (replaces alert())
    openModalBtn.addEventListener('click', openModal);

    // Closes the modal when clicking the button
    closeModalBtn.addEventListener('click', closeModal);

    // Optional: closes when clicking outside the modal box
    workModal.addEventListener('click', (event) => {
      if (event.target === workModal) {
        closeModal();
      }
    });
  </script>

</body>
</html>
```
