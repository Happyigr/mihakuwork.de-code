<div class="centered-container">
  <div class="circle-text">Smth</div>
</div>

<style>
  .centered-container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh; /* Full viewport height */
  }

  .circle-text {
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 50px;
    width: var(--circle-size);
    height: var(--circle-size);
    border-radius: 50%; /* makes it a perfect circle */
    background: linear-gradient(
      90deg,
      rgba(254, 157, 32, 1) -100%,
      rgba(217, 217, 217, 1) 200%
    );
  }
</style>
