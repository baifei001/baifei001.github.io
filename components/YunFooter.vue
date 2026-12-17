<script lang="ts" setup>
import { useIntervalFn, useSessionStorage } from '@vueuse/core'
import YunFooter from 'valaxy-theme-yun/components/YunFooter.vue'
import { onMounted, ref, watch } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const counts = useSessionStorage('baifei:site-counts', { pv: '', uv: '' }, { initOnMounted: true })
const unavailable = ref(false)
const startedAt = Date.parse('2025-04-26T00:00:00+08:00')
const days = ref<number>()
const clock = ref('--:--:--')

function updateClock() {
  const elapsed = Date.now() - startedAt
  days.value = Math.floor(elapsed / 86400000)
  clock.value = new Date(elapsed).toISOString().slice(11, 19)
}

useIntervalFn(updateClock, 1000)

// 不蒜子通过 JSONP 返回计数，每次请求使用独立的回调，避免切页后旧数据覆盖新数据。
function countVisit() {
  let timer: number
  let script: HTMLScriptElement
  let callback: string

  function cleanup() {
    window.clearTimeout(timer)
    script.onerror = null
    script.remove()
    Reflect.deleteProperty(window, callback)
  }

  function request(retry: boolean) {
    function failed() {
      cleanup()
      if (retry)
        timer = window.setTimeout(() => request(false), 1000)
      else
        unavailable.value = true
    }

    callback = `BusuanziCallback_${Math.floor(Math.random() * 2 ** 40)}`
    Reflect.set(window, callback, (data: { site_pv: number, site_uv: number }) => {
      if (![data?.site_pv, data?.site_uv].every(n => Number.isSafeInteger(n) && n >= 0))
        return failed()

      cleanup()
      counts.value = {
        pv: data.site_pv.toLocaleString('zh-CN'),
        uv: data.site_uv.toLocaleString('zh-CN'),
      }
      unavailable.value = false
    })
    script = document.createElement('script')
    script.src = `https://busuanzi.ibruce.info/busuanzi?jsonpCallback=${callback}`
    script.referrerPolicy = 'origin'
    script.onerror = failed
    timer = window.setTimeout(failed, 5000)
    document.head.append(script)
  }

  request(true)
  return cleanup
}

onMounted(() => {
  updateClock()
  watch(() => route.path, (_, __, onCleanup) => {
    onCleanup(countVisit())
  }, { immediate: true, flush: 'post' })
})
</script>

<template>
  <YunFooter class="blog-footer">
    <dl class="site-stats">
      <div>
        <dt><i class="i-ri-time-line" aria-hidden="true" />本站运行</dt>
        <dd>{{ days ?? '--' }} <small>天</small> <span class="clock">{{ clock }}</span></dd>
      </div>
      <div>
        <dt><i class="i-ri-eye-line" aria-hidden="true" />总访问量</dt>
        <dd id="busuanzi_value_site_pv">{{ counts.pv || (unavailable ? '暂不可用' : '…') }}</dd>
      </div>
      <div>
        <dt><i class="i-ri-group-line" aria-hidden="true" />访客人数</dt>
        <dd id="busuanzi_value_site_uv">{{ counts.uv || (unavailable ? '暂不可用' : '…') }}</dd>
      </div>
    </dl>
    <small v-if="unavailable && counts.pv" class="stats-note">统计暂未更新，显示上次数据</small>
  </YunFooter>
</template>

<style scoped>
.blog-footer {
  align-items: center;
  padding-bottom: 2rem;
  letter-spacing: 0;
  font-size: 0.8125rem;
}

.site-stats {
  order: -1;
  display: grid;
  grid-template-columns: 1.4fr 1fr 1fr;
  width: min(100%, 33rem);
  margin: 0 0 1rem;
  padding-block: 1.25rem;
  border-block: 1px solid var(--va-c-divider);
}

.site-stats > div + div {
  border-left: 1px solid var(--va-c-divider);
}

.stats-note {
  order: -1;
  margin: -0.5rem 0 0.5rem;
}

dt {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.375rem;
  font-size: 0.8125rem;
}

dt i {
  color: var(--va-c-primary);
  font-size: 1rem;
}

dd {
  margin: 0.25rem 0 0;
  color: var(--va-c-text);
  font-size: 1.125rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  line-height: 1.5;
}

small, .clock {
  color: var(--va-c-text-light);
  font-size: 0.8125rem;
  font-weight: 400;
}

.blog-footer :deep(.powered) {
  margin: 0;
}

@media (max-width: 480px) {
  .site-stats {
    grid-template-columns: 1fr 1fr;
    row-gap: 1rem;
  }

  .site-stats > div:first-child {
    grid-column: 1 / -1;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
  }

  .site-stats > div:nth-child(2) {
    border: none;
  }

  dd {
    font-size: 1rem;
    margin: 0;
  }
}

@media (max-width: 375px) {
  .blog-footer {
    padding-bottom: 4.5rem;
  }
}
</style>

