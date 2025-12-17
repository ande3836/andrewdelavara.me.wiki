<footer>
  <div class="footer-inner">
    <div class="footer-left">
      © <span id="year"></span> Andrew Delavara
    </div>

    <div class="footer-right">
      <a href="mailto:andrew@example.com" class="footer-link">Email</a>
      <a href="https://www.linkedin.com/in/your-link" target="_blank" rel="noopener" class="footer-link">
        LinkedIn
      </a>
      <a href="https://github.com/your-github" target="_blank" rel="noopener" class="footer-link">
        GitHub
      </a>
    </div>
  </div>
</footer>

<script>
  // Automatically update the year
  document.getElementById("year").textContent = new Date().getFullYear();
</script>
