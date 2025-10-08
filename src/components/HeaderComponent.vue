<template>
    <header class="header">
      <div class="header-left">
        <img src="/LogoFinal.png" alt="Logo" class="logo" width="64" height="64">
        <h2 class="header-title">VisionWeb</h2>
      </div>
    </header>
  </template>

<script setup>

</script>

<style scoped>

.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 70px;
  padding: 1rem 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: rgba(13, 13, 13, 0.7);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(20px);
  z-index: 1000;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
}

.header-left {
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.logo {
  flex-shrink: 0;
  filter: drop-shadow(0 0 10px rgba(49, 62, 248, 0.5));
}

.header-title {
  margin: 0;
  font-size: 1.8rem;
  font-weight: bold;
  background: linear-gradient(90deg, #313ef8, #7049fa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  text-shadow: 0 0 30px rgba(112, 73, 250, 0.3);
}
</style>