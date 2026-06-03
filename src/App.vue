<template>
  <div class="sms-app">
    <header class="app-header">
      <div class="header-inner">
        <div class="brand">
          <span class="brand-icon">💬</span>
          <span class="brand-name">WhatsApp Sender</span>
        </div>
        <span class="badge">{{ users.length }} contacts</span>
      </div>
    </header>

    <main class="main-content">
      <!-- Compose Message Panel -->
      <section class="compose-panel">
        <h2 class="section-title">Message template</h2>
        <textarea
          v-model="messageTemplate"
          class="message-textarea"
          placeholder="Write your message... Use {name}, {position}, {branch} to personalize."
          rows="4"
        />
        <div class="hint-tags">
          <span class="tag" @click="insertTag('{name}')"><code>{name}</code></span>
          <span class="tag" @click="insertTag('{position}')"><code>{position}</code></span>
          <span class="tag" @click="insertTag('{branch}')"><code>{branch}</code></span>
          <span class="tag" @click="insertTag('{sector}')"><code>{sector}</code></span>
        </div>
        <p class="hint">Click a tag above to insert it into your message.</p>
      </section>

      <!-- User List -->
      <section class="contacts-section">
        <div class="contacts-header">
          <h2 class="section-title">Contacts</h2>
          <div class="filter-row">
            <select v-model="filterStatus" class="filter-select">
              <option value="">All statuses</option>
              <option value="completed">Completed</option>
              <option value="pending">Pending</option>
            </select>
          </div>
        </div>

        <div class="contact-list">
          <div v-for="user in filteredUsers" :key="user.user_id" class="contact-card">
            <div class="contact-inner">
              <div class="avatar">{{ initials(user.name) }}</div>
              <div class="contact-info">
                <p class="contact-name">{{ user.name }}</p>
                <p class="contact-meta">{{ user.position }} · {{ user.branchName }}</p>
                <p class="contact-phone">{{ user.phone }}</p>
              </div>
              <div class="contact-right">
                <span class="status-badge" :class="user.status">{{ user.status }}</span>
                <button class="btn btn-wa" @click="openWhatsApp(user)">
                  <span class="wa-icon">📲</span> Send
                </button>
              </div>
            </div>
          </div>

          <p v-if="filteredUsers.length === 0" class="empty">No contacts found.</p>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

// ── User data — replace with your real data source (API, props, etc.) ──
const users = ref([
  {
    name: "Test User",
    email: "test@apb.com.la",
    phone: "02078387878",
    user_id: "00330",
    position: "ວິຊາການ",
    sector: "ພະນັກງານບັນຊີ-ເທວເລີ",
    branchName: "ໜ່ວຍບໍລິການ ປາກງື່ມ",
    status: "completed",
    form_type: "register",
  },
  // Add more users here...
]);

const messageTemplate = ref(
  "ສະບາຍດີ {name},\nທ່ານໄດ້ລົງທະບຽນສຳເລັດແລ້ວ.\nຕຳແໜ່ງ: {position}\nສາຂາ: {branch}",
);
const filterStatus = ref("");

// ── Filter ────────────────────────────────────────────────────
const filteredUsers = computed(() =>
  filterStatus.value ? users.value.filter((u) => u.status === filterStatus.value) : users.value,
);

// ── Helpers ───────────────────────────────────────────────────
function initials(name) {
  // Handle Lao names — take last 2 meaningful words
  const parts = name.trim().split(/\s+/);
  return parts
    .slice(-2)
    .map((w) => w[0])
    .join("")
    .toUpperCase();
}

function buildMessage(user) {
  return messageTemplate.value
    .replace("{name}", user.name)
    .replace("{position}", user.position)
    .replace("{branch}", user.branchName)
    .replace("{sector}", user.sector);
}

// ── WhatsApp Click-to-Chat ────────────────────────────────────
// Strips leading 0 and prepends Laos country code +856
function formatPhone(phone) {
  const digits = phone.replace(/\D/g, "");
  return digits.startsWith("0") ? `856${digits.slice(1)}` : digits;
}

function openWhatsApp(user) {
  const phone = formatPhone(user.phone);
  const message = encodeURIComponent(buildMessage(user));
  window.open(`https://wa.me/${phone}?text=${message}`, "_blank");
}

// ── Tag insertion ─────────────────────────────────────────────
function insertTag(tag) {
  messageTemplate.value += tag;
}
</script>

<style scoped>
.sms-app {
  min-height: 100vh;
  background: #f5f4f0;
  font-family: "Georgia", serif;
}

.app-header {
  background: #075e54;
  padding: 0 2rem;
}
.header-inner {
  max-width: 720px;
  margin: 0 auto;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.brand {
  display: flex;
  align-items: center;
  gap: 10px;
}
.brand-icon {
  font-size: 20px;
}
.brand-name {
  color: #fff;
  font-size: 17px;
  letter-spacing: 0.02em;
}
.badge {
  background: #054d44;
  color: #9fd3cc;
  font-size: 12px;
  padding: 3px 10px;
  border-radius: 20px;
  font-family: "Courier New", monospace;
}

.main-content {
  max-width: 720px;
  margin: 0 auto;
  padding: 2.5rem 2rem;
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}

.section-title {
  font-size: 13px;
  font-weight: 400;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #888;
  margin-bottom: 0.75rem;
}

.compose-panel {
  display: flex;
  flex-direction: column;
}
.message-textarea {
  width: 100%;
  padding: 14px 16px;
  font-family: "Georgia", serif;
  font-size: 15px;
  border: 1.5px solid #d5d3cc;
  border-radius: 8px;
  background: #fff;
  color: #1a1a1a;
  resize: vertical;
  line-height: 1.8;
  box-sizing: border-box;
  transition: border-color 0.15s;
}
.message-textarea:focus {
  outline: none;
  border-color: #075e54;
}

.hint-tags {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: 10px;
}
.tag {
  cursor: pointer;
  transition: opacity 0.15s;
}
.tag:hover {
  opacity: 0.7;
}
.tag code {
  background: #e2f5f2;
  color: #075e54;
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-family: "Courier New", monospace;
  border: 1px solid #b2ddd8;
}

.hint {
  font-size: 12.5px;
  color: #aaa;
  margin-top: 8px;
}

.contacts-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.75rem;
}
.filter-select {
  padding: 6px 12px;
  border: 1.5px solid #d5d3cc;
  border-radius: 6px;
  font-size: 13px;
  background: #fff;
  color: #444;
  cursor: pointer;
}
.filter-select:focus {
  outline: none;
  border-color: #075e54;
}

.contact-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.contact-card {
  background: #fff;
  border: 1.5px solid #e4e2da;
  border-radius: 10px;
  transition: border-color 0.15s;
}
.contact-card:hover {
  border-color: #b2ddd8;
}

.contact-inner {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 16px;
}

.avatar {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: #075e54;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  font-family: "Courier New", monospace;
  letter-spacing: 0.05em;
  flex-shrink: 0;
}

.contact-info {
  flex: 1;
  min-width: 0;
}
.contact-name {
  font-size: 15px;
  color: #1a1a1a;
  margin: 0 0 2px;
}
.contact-meta {
  font-size: 12.5px;
  color: #888;
  margin: 0 0 2px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.contact-phone {
  font-size: 12.5px;
  color: #aaa;
  margin: 0;
  font-family: "Courier New", monospace;
}

.contact-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8px;
  flex-shrink: 0;
}

.status-badge {
  font-size: 11px;
  padding: 2px 8px;
  border-radius: 20px;
  font-family: "Courier New", monospace;
  text-transform: capitalize;
}
.status-badge.completed {
  background: #e2f5f2;
  color: #075e54;
}
.status-badge.pending {
  background: #fff8e1;
  color: #b8860b;
}

.btn-wa {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 7px 16px;
  border-radius: 6px;
  font-size: 13px;
  cursor: pointer;
  font-family: "Georgia", serif;
  background: #25d366;
  color: #fff;
  border: none;
  transition:
    background 0.15s,
    transform 0.1s;
  white-space: nowrap;
}
.btn-wa:hover {
  background: #1ebe5d;
}
.btn-wa:active {
  transform: scale(0.97);
}
.wa-icon {
  font-size: 14px;
}

.empty {
  text-align: center;
  color: #bbb;
  font-size: 14px;
  padding: 2rem 0;
}
</style>
