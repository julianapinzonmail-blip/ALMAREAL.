  }, 4000);
}
// ---- Smooth scroll para navegación ----
// ---- Smooth Scroll ----
function initSmoothScroll() {
  document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', (e) => {
  });
}
// ---- Inicialización ----
// ---- Init ----
document.addEventListener('DOMContentLoaded', () => {
  initNav();
  initCosmicOverlay();
  initProductSelector();
  initShippingCalculator();
  initFAQ();
  initFadeIn();
  initHeroStarfield();
  initScrollTop();
  initShippingCalculator();
  initCheckoutForm();
  initSmoothScroll();
  // Botón de nueva afirmación
  const newAffBtn = document.getElementById('new-affirmation-btn');
  if (newAffBtn) {
    newAffBtn.addEventListener('click', mostrarAfirmacion);
  }
  // Mostrar afirmación inicial
  const affEl = document.getElementById('daily-affirmation');
  if (affEl) affEl.textContent = afirmaciones[afirmacionIndex];
  // Rotación automática de afirmación cada 8 segundos
  setInterval(mostrarAfirmacion, 8000);
});
// ---- Efecto parallax suave en el hero ----
window.addEventListener('scroll', () => {
  const hero = document.querySelector('.hero__image-wrap img');
  if (!hero) return;
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  const scrolled = window.scrollY;
  if (scrolled < window.innerHeight) {
    hero.style.transform = `scale(1.02) translateY(${scrolled * 0.04}px)`;
  }
}, { passive: true });

