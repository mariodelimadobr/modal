# modal
Modal using only HTML, CSS, and JS

## SRC

``` html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Modal Simples</title>
  <style>
    /* Estilização da caixa do modal */
    dialog {
      border: none;
      border-radius: 8px;
      padding: 24px;
      max-width: 400px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
      font-family: system-ui, sans-serif;
    }

    /* Fundo escurecido atrás do modal */
    dialog::backdrop {
      background: rgba(0, 0, 0, 0.5);
    }

    .modal-acoes {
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

  <!-- Botão de exemplo para disparar o modal -->
  <button id="abrirModal">Ver meu trabalho</button>

  <!-- Estrutura do Modal -->
  <dialog id="meuModal">
    <p>
      Meet my work 👉 
      <a href="https://crud-bmvc.com" target="_blank" rel="noopener noreferrer">
        https://crud-bmvc.com
      </a>
    </p>
    <div class="modal-acoes">
      <button id="fecharModal">Fechar</button>
    </div>
  </dialog>

  <script>
    const modal = document.getElementById('meuModal');
    const btnAbrir = document.getElementById('abrirModal');
    const btnFechar = document.getElementById('fecharModal');

    // Abre o modal (substitui o alert())
    btnAbrir.addEventListener('click', () => {
      modal.showModal();
    });

    // Fecha o modal ao clicar no botão
    btnFechar.addEventListener('click', () => {
      modal.close();
    });

    // Opcional: fecha ao clicar fora da caixa do modal
    modal.addEventListener('click', (event) => {
      if (event.target === modal) {
        modal.close();
      }
    });
  </script>

</body>
</html>
```
