<script setup>
</script>

<template>
  <div class="main">
    <div class="links">
      <div style="display: flex; gap: 50px;">
        <a href="http://192.168.77.131:8080" target="_blank">
          <div class="box">
            <img src="https://github.com/homarr-labs/dashboard-icons/blob/main/png/jenkins.png?raw=true" alt="">
            <p>Jenkins</p>
          </div>
        </a>
        <a href="http://192.168.1.112:81" target="_blank">
          <div class="box">
            <img src="https://github.com/homarr-labs/dashboard-icons/blob/main/png/gitlab.png?raw=true" alt="">
            <p>GitLab</p>
          </div>
        </a>
        <a href="http://192.168.1.113:9090" target="_blank">
          <div class="box">
            <img src="https://github.com/homarr-labs/dashboard-icons/blob/main/png/prometheus.png?raw=true" alt="">
            <p>Prometheus</p>
          </div>
        </a>
        <a href="http://192.168.1.113:8047" target="_blank">
          <div class="box">
            <img src="https://github.com/homarr-labs/dashboard-icons/blob/main/png/grafana.png?raw=true" alt="">
            <p>Grafana</p>
          </div>
        </a>
      </div>
      <br>
      <br>
      <div style="display: flex; gap: 50px;">
        <a href="http://192.168.1.113:80" target="_blank">
          <div class="box">
            <img src="../assets/dify-text.png" alt="">
            <p>Dify</p>
          </div>
        </a>
        <a href="http://192.168.1.23:8000" target="_blank">
          <div class="box">
            <img src="https://github.com/homarr-labs/dashboard-icons/blob/main/png/reactjs.png?raw=true" alt="">
            <p>信创治安哨</p>
          </div>
        </a>
        <a href="https://192.168.1.23:8888" target="_blank">
          <div class="box">
            <img src="https://github.com/homarr-labs/dashboard-icons/blob/main/png/wazuh.png?raw=true" alt="">
            <p>Wazuh</p>
          </div>
        </a>
      </div>
    </div>
  </div>
</template>

<style scoped>
img {
  margin-top: 20px;
  width: 50%;
  height: 50%;
  object-fit: contain;
}

.main {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100vh;
  text-align: center;
  background-color: #ffffff;
  font-family: Arial, sans-serif;
  /* background-image: url('src/assets/gr2077_1920_1080.png'); */
  background: -webkit-linear-gradient(90deg, #ec7513, #cc1414, #340548, #1a1820);
  background: linear-gradient(160deg, #ec7513, #cc1414, #340548, #1a1820);
}

/* .links {
  width: 40%;
  margin-top: 20px;
  display: flex;
  gap: 50px;
  flex-wrap: wrap;
  justify-content: center;
} */

a {
  text-decoration: none;
  color: #f6fbff;
  font-weight: bold;
  transition: color 0.2s;
}

a:hover {
  color: #ce3030;
}

.box {
  width: 150px;
  height: 200px;
  background-color: #7991a89d;
  border-radius: 15px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: rgba(0, 0, 0, 0.37) 0px 8px 32px 0px;
  transition: transform 0.3s ease;
}

.box:hover {
  transform: scale(1.1);
}
</style>
