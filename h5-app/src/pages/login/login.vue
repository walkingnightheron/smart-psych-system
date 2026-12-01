<script setup>
import { reactive, ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'
import { loginApi } from '../../api/h5'

const loading = ref(false)

const form = reactive({
  username: '',
  password: ''
})


onLoad(() => {
  const token = uni.getStorageSync('token')
  const cachedUser = uni.getStorageSync('user')
  if (token && cachedUser?.role === 'STUDENT') {
    form.username = cachedUser.username || ''
  }
})


async function submit() {
  const username = form.username.trim()
  const password = form.password

  if (!username) {
    uni.showToast({ title: '请输入学号账号', icon: 'none' })
    return
  }
  if (!password) {
    uni.showToast({ title: '请输入登录密码', icon: 'none' })
    return
  }

  loading.value = true
  try {
    const res = await loginApi({ username, password })
    const token = res?.data?.token || ''
    const user = res?.data?.user || null

    if (!token || !user) {
      uni.showToast({ title: '登录返回数据异常', icon: 'none' })
      return
    }

    if (user.role !== 'STUDENT') {
      uni.showModal({
        title: '请使用学生参与者账号登录H5端',
        content: `当前账号（${user.username}）角色为「${user.role}」，H5 参与端仅面向学生（STUDENT）开放。建议重新选择学生账号，或继续进入以验证服务端 403 角色权限拦截。`,
        confirmText: '重新选择',
        cancelText: '验证403拦截',
        confirmColor: '#2055A4',
        success: (modalRes) => {
          if (modalRes.confirm) {
            uni.removeStorageSync('token')
            uni.removeStorageSync('user')
          } else if (modalRes.cancel) {
            uni.setStorageSync('token', token)
            uni.setStorageSync('user', user)
            uni.reLaunch({ url: '/pages/activity/list' })
          }
        }
      })
      return
    }

    uni.setStorageSync('token', token)
    uni.setStorageSync('user', user)
    uni.showToast({ title: `欢迎，${user.realName || user.username}`, icon: 'none' })
    setTimeout(() => {
      uni.reLaunch({ url: '/pages/activity/list' })
    }, 200)
  } catch (error) {
    // Request layer already displays clear error message
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <view class="login-page">
    <view class="header">
      <view class="title">学生心理评估</view>
      <view class="subtitle">学校心理健康教育中心</view>
    </view>

    <view class="form-card">
      <view class="input-row">
        <text class="input-label">学号</text>
        <input
          v-model="form.username"
          class="input-control"
          placeholder="请输入学号"
          placeholder-class="input-placeholder"
          maxlength="32"
        />
      </view>

      <view class="input-row">
        <text class="input-label">密码</text>
        <input
          v-model="form.password"
          class="input-control"
          password
          placeholder="请输入密码"
          placeholder-class="input-placeholder"
          maxlength="64"
          @confirm="submit"
        />
      </view>

      <button
        class="login-btn"
        :class="{ 'is-loading': loading }"
        :disabled="loading"
        :loading="loading"
        @tap="submit"
      >
        {{ loading ? '登录中...' : '登录' }}
      </button>
    </view>

  </view>
</template>

<style scoped>
.login-page {
  min-height: 100vh;
  padding: 96rpx 40rpx 64rpx;
  background: #FFFFFF;
}

.header {
  margin-bottom: 64rpx;
}

.title {
  color: #1A1F2C;
  font-size: 48rpx;
  font-weight: 700;
  letter-spacing: 2rpx;
}

.subtitle {
  margin-top: 14rpx;
  color: #525B6B;
  font-size: 28rpx;
}

.form-card {
  padding: 8rpx 0;
}

.input-row {
  margin-bottom: 32rpx;
}

.input-label {
  display: block;
  margin-bottom: 14rpx;
  color: #1A1F2C;
  font-size: 28rpx;
  font-weight: 600;
}

.input-control {
  width: 100%;
  height: 92rpx;
  padding: 0 24rpx;
  border-radius: 10rpx;
  background: #FAFBFC;
  border: 1rpx solid #E8EAEE;
  color: #1A1F2C;
  font-size: 30rpx;
}

.input-control:focus {
  border-color: #2055A4;
  background: #FFFFFF;
}

.input-placeholder {
  color: #8A93A2;
  font-size: 28rpx;
}

.login-btn {
  margin-top: 16rpx;
  width: 100%;
  height: 96rpx;
  line-height: 96rpx;
  border-radius: 10rpx;
  background: #2055A4;
  color: #FFFFFF;
  font-size: 32rpx;
  font-weight: 600;
  text-align: center;
}

.login-btn:active {
  background: #184282;
}

.login-btn.is-loading {
  opacity: 0.85;
}

</style>
