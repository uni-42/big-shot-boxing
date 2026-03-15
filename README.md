# big-shot-boxing
<div class="game-content" data-id="169" style="position: relative; width: 480px; height: 800px;">
    <div id="allow_mobile_version"></div>

    <div class="game-iframe-container" id="game-player" style="position: relative; width: 100%; height: 100%;">
        <div id="mobile-back-button" draggable="true">
            <i class="bi bi-x-circle-fill"></i>
        </div>

        <!-- Botón pantalla completa -->
        <button id="fullscreen-btn" 
                style="position: absolute; top: 10px; right: 10px; z-index: 999; padding: 5px 10px; font-size: 14px;">
            🔲 Pantalla Completa
        </button>

        <iframe class="game-iframe" id="game-area" 
                src="https://htmlxm.github.io/h2/big-shot-boxing" 
                width="100%" height="100%" scrolling="none" frameborder="0" allowfullscreen>
        </iframe>
    </div>
</div>

<script>
    const fullscreenBtn = document.getElementById('fullscreen-btn');
    const gamePlayer = document.getElementById('game-player');
    const gameIframe = document.getElementById('game-area');

    fullscreenBtn.addEventListener('click', () => {
        // Pedir pantalla completa al contenedor
        if (gamePlayer.requestFullscreen) {
            gamePlayer.requestFullscreen();
        } else if (gamePlayer.webkitRequestFullscreen) { /* Safari */
            gamePlayer.webkitRequestFullscreen();
        } else if (gamePlayer.msRequestFullscreen) { /* IE11 */
            gamePlayer.msRequestFullscreen();
        }
    });

    // Ajustar iframe automáticamente cuando cambia el tamaño de la pantalla completa
    function resizeIframe() {
        gameIframe.style.width = window.innerWidth + 'px';
        gameIframe.style.height = window.innerHeight + 'px';
    }

    // Detecta cambios de pantalla completa y ajusta tamaño
    document.addEventListener('fullscreenchange', resizeIframe);
    document.addEventListener('webkitfullscreenchange', resizeIframe);
    document.addEventListener('msfullscreenchange', resizeIframe);

    // Ajusta también si la ventana se redimensiona
    window.addEventListener('resize', resizeIframe);
</script>
