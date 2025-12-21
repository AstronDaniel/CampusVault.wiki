---

<div class="footer-content">
  <div class="footer-section">
    <h4>CampusVault</h4>
    <p>Your Digital Campus Resource Hub</p>
  </div>
  
  <div class="footer-section">
    <h4>Quick Links</h4>
    <ul>
      <li><a href="User-Documentation/Getting-Started">Getting Started</a></li>
      <li><a href="Developer-Documentation/Contributing-Guide">Contributing</a></li>
      <li><a href="Community-Resources/Support">Support</a></li>
      <li><a href="Community-Resources/FAQ">FAQ</a></li>
    </ul>
  </div>
  
  <div class="footer-section">
    <h4>Community</h4>
    <ul>
      <li><a href="https://github.com/AstronDaniel/CampusVault">GitHub Repository</a></li>
      <li><a href="Community-Resources/Code-of-Conduct">Code of Conduct</a></li>
      <li><a href="Community-Resources/Feature-Requests">Feature Requests</a></li>
      <li><a href="Project-Information/License">License</a></li>
    </ul>
  </div>
</div>

<div class="footer-bottom">
  <p>&copy; 2024 CampusVault Project. Licensed under the <a href="Project-Information/License">MIT License</a>.</p>
  <p>Built with ❤️ by the open source community.</p>
</div>

<style>
.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--md-spacing-lg, 24px);
  margin: var(--md-spacing-xl, 32px) 0;
  padding: var(--md-spacing-lg, 24px) 0;
  border-top: 1px solid var(--md-outline-variant, #CAC4D0);
}

.footer-section h4 {
  color: var(--md-primary, #6750A4);
  margin: 0 0 var(--md-spacing-md, 16px) 0;
  font-size: 1rem;
  font-weight: 500;
}

.footer-section ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-section li {
  margin-bottom: var(--md-spacing-xs, 4px);
}

.footer-section a {
  color: var(--md-on-surface-variant, #49454F);
  text-decoration: none;
  font-size: 0.875rem;
}

.footer-section a:hover {
  color: var(--md-primary, #6750A4);
  text-decoration: underline;
}

.footer-bottom {
  text-align: center;
  padding-top: var(--md-spacing-md, 16px);
  border-top: 1px solid var(--md-outline-variant, #CAC4D0);
  color: var(--md-on-surface-variant, #49454F);
  font-size: 0.875rem;
}

.footer-bottom p {
  margin: var(--md-spacing-xs, 4px) 0;
}
</style>