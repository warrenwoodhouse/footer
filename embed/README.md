Embed Code for the Plugin

```
<!-- Footer Plugin -->
<!-- Author: Warren Woodhouse (T-Codes) -->
<!-- Documentation & Embed Code: warrenwoodhouse.github.io/footer/embed -->
<style>
.footer-columns {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 2rem;
}

@media (max-width: 768px) {
    .footer-columns {
        grid-template-columns: 1fr;
    }
}
</style>
<script src="https://warrenwoodhouse.github.io/footer/plugin.js"></script>

<!-- Footer -->
<site-footer>
<div class="footer-columns">
</site-footer>
```
