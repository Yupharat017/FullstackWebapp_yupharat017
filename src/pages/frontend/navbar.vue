<template>
  <div class="navbar">
    <div class="logo">
      <router-link to="/">
        <img :src="logo" alt="Logo" />
      </router-link>
    </div>
    <div class="wrapper">
      <router-link to="/">Home</router-link>
      <router-link to="/products">Products</router-link>

      <template v-if="username">
        <div class="user-info">
          <img :src="avatarUrl" alt="Avatar" class="avatar" />
          <span>{{ username }}</span>
        </div>
        <div class="logout">
          <button class="logout-btn" @click="logout">Logout</button>
        </div>
      </template>

      <div v-else>
        <router-link to="/login">Login</router-link>
      </div>
    </div>
  </div>
</template>

<script>
import logo from "@/assets/logo.png";
import emitter from "@/eventBus.js";

export default {
  name: "Navbar", // ✅ ชื่อ component ขึ้นต้นด้วยตัวใหญ่
  data() {
    return {
      user: JSON.parse(localStorage.getItem("user")),
      logo,
    };
  },
  computed: {
    avatarUrl() {
      return this.user?.avatar
        ? `http://localhost:3000/uploads/${this.user.avatar}`
        : "https://dummyimage.com/40x40/cccccc/000000.png&text=Avatar";
    },
    username() {
      return this.user?.username || "";
    },
  },
  created() {
    window.addEventListener("storage", this.syncUser);
    emitter.on("userChanged", this.onUserChanged);
  },
  beforeUnmount() { // ✅ Vue 3 ใช้ beforeUnmount
    window.removeEventListener("storage", this.syncUser);
    emitter.off("userChanged", this.onUserChanged);
  },
  methods: {
    syncUser() {
      this.user = JSON.parse(localStorage.getItem("user"));
    },
    onUserChanged(newUser) {
      this.user = newUser;
    },
    logout() {
      localStorage.removeItem("token");
      localStorage.removeItem("user");
      this.user = null;
      this.$router.push("/login");
      emitter.emit("userChanged", null);
    },
  },
};
</script>

<style scoped>
/* Navbar Styles */
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap");

.navbar {
  display: flex;
  align-items: center;
  background-color: #f7f4f4;
  padding: 10px 20px;
  font-family: 'Poppins', sans-serif;
  gap: 20px;
}

.logo {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  cursor: pointer;
  width: 70px;
  height: 70px;
}

.logo img {
  max-height: 70px;
  width: auto;
  transition: transform 0.3s ease;
}

.logo:hover img {
  transform: scale(1.05);
}

.wrapper {
  flex-grow: 1;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 15px;
}

.navbar a {
  color: #333; /* ✅ แก้เป็นสีเข้ม มองเห็นชัด */
  text-decoration: none;
  font-weight: 500;
  font-size: 22px;
  padding: 8px 12px;
  border-radius: 4px;
  transition: color 0.3s ease;
}

.navbar a:hover {
  background-color: #4facfe;
  color: white;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #333; /* ✅ ให้ตัวอักษรเห็นชัด */
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}

.logout-btn {
  padding: 10px 20px;
  background-color: #4facfe; /* ✅ ปรับปุ่มให้อ่านง่าย */
  color: white;
  border: none;
  border-radius: 4px;
  font-weight: bold;
  font-size: 18px;
  cursor: pointer;
  white-space: nowrap;
}

.logout-btn:hover {
  background-color: #3a8de0;
}
</style>