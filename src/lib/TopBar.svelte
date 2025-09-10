<div class="top-bar">
  <div class="top-item">University</div>
  <div class="top-item">Work</div>
  <div class="top-item">Certificates</div>
  <div class="top-item">Hobby</div>
</div>

<style>
  .top-bar {
    display: flex;
    justify-content: center; /* centers the items horizontally */
    align-items: center; /* centers the items vertically */
    gap: 100px; /* spacing between divs */
    height: 60px; /* height of the top bar */
    position: fixed; /* optional: makes it stick to the top */
    top: 0;
    width: 100%;
    z-index: 1000;
  }

  .top-item {
    position: relative;
    cursor: pointer;
    padding: 10px 0;
    transition:
      transform 0.3s ease,
      color 0.3s ease;
  }

  .top-item::after {
    content: "";
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 2px;
    background-color: var(--text-color); /* the color of the hover line */
    border-radius: 999px;
    transition: background-color 0.3s ease;
  }

  .top-item:hover {
    transform: scale(var(--text-on-hover-scale));
    color: var(--text-on-hover-color);
  }

  .top-item:hover::after {
    background-color: var(--text-on-hover-color);
  }
</style>
