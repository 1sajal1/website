/* ================= THEME TOGGLE (saved in localStorage) ================= */
const root = document.documentElement;
const themeBtn = document.getElementById('themeBtn');
const saved = localStorage.getItem('theme');
if (saved) root.setAttribute('data-theme', saved);
updateThemeIcon();

themeBtn.addEventListener('click', () => {
  const next = root.getAttribute('data-theme') === 'light' ? 'dark' : 'light';
  root.setAttribute('data-theme', next);
  localStorage.setItem('theme', next);
  updateThemeIcon();
});

function updateThemeIcon(){
  themeBtn.textContent = root.getAttribute('data-theme') === 'light' ? '☀️' : '🌙';
}

/* ================= MOBILE MENU ================= */
const menuBtn = document.getElementById('menuBtn');
const navLinks = document.getElementById('navLinks');
menuBtn.addEventListener('click', () => navLinks.classList.toggle('open'));
navLinks.querySelectorAll('a').forEach(a =>
  a.addEventListener('click', () => navLinks.classList.remove('open'))
);

/* ================= SCROLL REVEAL ================= */
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting){
      e.target.classList.add('visible');
      observer.unobserve(e.target);
    }
  });
}, { threshold: 0.12 });
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

/* ================= ACTIVE NAV LINK ON SCROLL ================= */
const sections = [...document.querySelectorAll('section[id], header[id]')];
const links = [...navLinks.querySelectorAll('a')];
window.addEventListener('scroll', () => {
  const y = window.scrollY + 120;
  let current = '';
  sections.forEach(s => { if (s.offsetTop <= y) current = s.id; });
  links.forEach(l => l.classList.toggle('active', l.getAttribute('href') === '#' + current));
}, { passive: true });

/* ================= CONTACT FORM -> mailto ================= */
const form = document.getElementById('contactForm');
const statusEl = document.getElementById('status');
form.addEventListener('submit', (e) => {
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  const email = document.getElementById('email').value.trim();
  const message = document.getElementById('message').value.trim();

  if (!name || !email || !message){
    statusEl.style.color = '#f85149';
    statusEl.textContent = 'Please fill in all fields.';
    return;
  }
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){
    statusEl.style.color = '#f85149';
    statusEl.textContent = 'Please enter a valid email address.';
    return;
  }

  const subject = encodeURIComponent(`Portfolio enquiry from ${name}`);
  const body = encodeURIComponent(`${message}\n\n— ${name}\n${email}`);
  window.location.href = `mailto:sajalluitel4@gmail.com?subject=${subject}&body=${body}`;

  statusEl.style.color = 'var(--accent-2)';
  statusEl.textContent = 'Opening your email app…';
  form.reset();
});

/* ================= YEAR ================= */
document.getElementById('year').textContent = new Date().getFullYear();
