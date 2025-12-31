<template>
  <div class="app-container">
    <header class="header">
      <div class="header-content">
        <h1 class="title">前端工程师（实习）</h1>
        <nav class="nav">
          <a href="#" class="nav-link">首页</a>
          <a href="#" class="nav-link">职位描述</a>
          <a href="#" class="nav-link">要求</a>
          <a href="#" class="nav-link">申请</a>
        </nav>
      </div>
    </header>
    
    <main class="main-content">
      <section class="job-description">
        <h2 class="section-title">职位描述</h2>
        <div class="content-card">
          <p>负责公司产品的前端开发工作，参与产品设计和技术实现，与后端工程师协作完成产品功能。</p>
          <ul>
            <li>使用HTML、CSS、JavaScript等技术开发前端页面</li>
            <li>参与产品需求分析和技术方案设计</li>
            <li>优化页面性能和用户体验</li>
            <li>维护和升级现有系统</li>
          </ul>
        </div>
      </section>
      
      <section class="requirements">
        <h2 class="section-title">任职要求</h2>
        <div class="content-card">
          <h3>基本要求</h3>
          <ul>
            <li>计算机相关专业，在校学生</li>
            <li>熟悉HTML、CSS、JavaScript基础</li>
            <li>了解至少一种前端框架（Vue/React/Angular）</li>
            <li>具备良好的学习能力和团队协作精神</li>
          </ul>
          
          <h3>加分项</h3>
          <ul>
            <li>有实际项目经验</li>
            <li>熟悉TypeScript</li>
            <li>了解前端工程化工具</li>
            <li>有开源项目贡献</li>
          </ul>
        </div>
      </section>
      
      <section class="application">
        <h2 class="section-title">申请方式</h2>
        <div class="content-card">
          <form class="application-form">
            <div class="form-group">
              <label for="name">姓名</label>
              <input type="text" id="name" name="name" required>
            </div>
            
            <div class="form-group">
              <label for="email">邮箱</label>
              <input type="email" id="email" name="email" required>
            </div>
            
            <div class="form-group">
              <label for="resume">简历</label>
              <input type="file" id="resume" name="resume" accept=".pdf,.doc,.docx" required>
            </div>
            
            <div class="form-group">
              <label for="message">自我介绍</label>
              <textarea id="message" name="message" rows="4" required></textarea>
            </div>
            
            <button type="submit" class="submit-btn">提交申请</button>
          </form>
        </div>
      </section>
    </main>
    
    <footer class="footer">
      <div class="footer-content">
        <p>&copy; 2025 公司名称. 保留所有权利.</p>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background-color: #1976d2;
  color: white;
  padding: 1rem 0;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.title {
  margin: 0;
  font-size: 1.5rem;
}

.nav {
  display: flex;
  gap: 1rem;
}

.nav-link {
  color: white;
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.nav-link:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

.main-content {
  flex: 1;
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.section-title {
  font-size: 2rem;
  margin-bottom: 1.5rem;
  color: #333;
}

.content-card {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  padding: 2rem;
  margin-bottom: 2rem;
}

.content-card ul {
  list-style-type: disc;
  padding-left: 1.5rem;
  margin-bottom: 1.5rem;
}

.content-card li {
  margin-bottom: 0.5rem;
}

.content-card h3 {
  margin-top: 1.5rem;
  margin-bottom: 1rem;
  color: #1976d2;
}

.application-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-weight: 600;
  color: #333;
}

.form-group input,
.form-group textarea {
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #1976d2;
  box-shadow: 0 0 0 2px rgba(25, 118, 210, 0.2);
}

.submit-btn {
  background-color: #1976d2;
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.3s;
  align-self: flex-start;
}

.submit-btn:hover {
  background-color: #1565c0;
}

.footer {
  background-color: #333;
  color: white;
  padding: 1rem 0;
  margin-top: auto;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  text-align: center;
}
</style>
