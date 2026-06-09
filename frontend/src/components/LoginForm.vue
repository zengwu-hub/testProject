<template>
  <div class="login-container">
    <form class="login-form" @submit.prevent="handleLogin">
      <h2>欢迎登录</h2>
      
      <div class="form-group">
        <label for="username">用户名</label>
        <input
          id="username"
          v-model="formData.username"
          type="text"
          placeholder="请输入用户名"
          required
          autocomplete="username"
        />
      </div>
      
      <div class="form-group">
        <label for="password">密码</label>
        <input
          id="password"
          v-model="formData.password"
          type="password"
          placeholder="请输入密码"
          required
          autocomplete="current-password"
        />
      </div>
      
      <div v-if="errorMessage" class="error-message">
        {{ errorMessage }}
      </div>
      
      <button type="submit" :disabled="loading" class="login-btn">
        {{ loading ? '登录中...' : '登录' }}
      </button>
      
      <div v-if="userInfo" class="user-info">
        <p>✅ 登录成功！</p>
        <p>用户: {{ userInfo.username }}</p>
        <p>邮箱: {{ userInfo.email }}</p>
        <button type="button" @click="handleLogout" class="logout-btn">退出登录</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const API_BASE = 'http://127.0.0.1:8000'

const formData = ref({
  username: '',
  password: ''
})

const loading = ref(false)
const errorMessage = ref('')
const userInfo = ref(null)
const token = ref(localStorage.getItem('access_token') || '')

const api = axios.create({
  baseURL: API_BASE,
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  }
})

// 获取用户信息
const fetchUserInfo = async () => {
  try {
    const response = await api.get('/users/me', {
      headers: {
        Authorization: `Bearer ${token.value}`
      }
    })
    userInfo.value = response.data
    return true
  } catch (error) {
    console.error('Failed to fetch user info:', error)
    return false
  }
}

// 处理登录
const handleLogin = async () => {
  loading.value = true
  errorMessage.value = ''
  
  try {
    const params = new URLSearchParams()
    params.append('username', formData.value.username)
    params.append('password', formData.value.password)
    
    const response = await api.post('/token', params)
    
    token.value = response.data.access_token
    localStorage.setItem('access_token', token.value)
    
    // 获取用户信息
    const userLoaded = await fetchUserInfo()
    
    if (userLoaded) {
      formData.value.username = ''
      formData.value.password = ''
    }
  } catch (error) {
    if (error.response?.status === 401) {
      errorMessage.value = '用户名或密码错误'
    } else {
      errorMessage.value = '登录失败，请检查网络连接'
    }
    console.error('Login error:', error)
  } finally {
    loading.value = false
  }
}

// 处理退出
const handleLogout = () => {
  token.value = ''
  userInfo.value = null
  localStorage.removeItem('access_token')
}

// 页面加载时检查是否已登录
if (token.value) {
  fetchUserInfo()
}
</script>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.login-form {
  background: white;
  padding: 2.5rem;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 360px;
}

.login-form h2 {
  text-align: center;
  color: #333;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
}

.form-group {
  margin-bottom: 1.25rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #555;
  font-size: 0.9rem;
  font-weight: 500;
}

.form-group input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.2s;
}

.form-group input:focus {
  outline: none;
  border-color: #667eea;
}

.error-message {
  color: #dc3545;
  background: #ffe6e6;
  padding: 0.75rem;
  border-radius: 6px;
  margin-bottom: 1rem;
  font-size: 0.9rem;
  text-align: center;
}

.login-btn {
  width: 100%;
  padding: 0.875rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.login-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
}

.login-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.user-info {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid #eee;
  text-align: center;
}

.user-info p {
  color: #666;
  margin: 0.5rem 0;
  font-size: 0.9rem;
}

.logout-btn {
  margin-top: 1rem;
  padding: 0.5rem 1.5rem;
  background: #6c757d;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.9rem;
}

.logout-btn:hover {
  background: #5a6268;
}
</style>
