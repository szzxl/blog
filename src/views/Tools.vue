<template>
  <div class="tools">
    <header class="page-header container">
      <h1>工具</h1>
    </header>

    <div class="container tools-content">
      <article class="tool-card" aria-labelledby="nginx-lens-title">
        <h2 id="nginx-lens-title">nginxLens</h2>
        <p>
          自托管的 Nginx 日志分析与流量监控平台。集中查看多个站点的访问统计，查询 IP 归属地，并在多台服务器上封禁指定 IP。
        </p>
        <a
          class="project-link"
          href="https://github.com/suzzxl10/nginxLens"
          target="_blank"
          rel="noopener noreferrer"
        >
          在 GitHub 查看项目
          <el-icon aria-hidden="true"><TopRight /></el-icon>
        </a>
      </article>
    </div>
  </div>
</template>

<script setup lang="ts">
import { TopRight } from '@element-plus/icons-vue'
</script>

<style scoped lang="scss">
.page-header.container {
  width: calc(100% - clamp(48px, 4vw, 64px));
  padding-inline: 0;
}

.tools-content {
  padding-bottom: 48px;
}

.tool-card {
  padding: 40px;
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 5px;

  h2 {
    font-family: var(--font-display);
    font-size: 30px;
    line-height: 1.4;
    color: var(--text-primary);
  }

  p {
    max-width: 42em;
    margin-top: 12px;
    font-size: 15px;
    color: var(--text-secondary);
    line-height: 1.8;
  }
}

.project-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  min-height: 44px;
  margin-top: 24px;
  padding: 10px 18px;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-btn);
  color: var(--text-primary);
  font-size: 14px;
  text-decoration: none;

  &:hover {
    border-color: var(--color-accent);
    color: var(--color-accent);
  }

  &:focus-visible {
    outline: 2px solid var(--color-accent);
    outline-offset: 4px;
  }
}

@media (max-width: 760px) {
  .page-header.container {
    width: calc(100% - 32px);
  }

  .tools-content {
    padding-bottom: 24px;
  }

  .tool-card {
    padding: 24px;
  }
}
</style>
