<template>
  <header class="header">
    <div class="logo">Abdullah Vue</div>
    <ul>
      <li>
        <router-link to="/"><a>Home</a></router-link>
      </li>
      <li>
        <router-link to="/about"><a>About</a></router-link>
      </li>
      <li>
        <router-link to="/HelpView"> <a>Help</a></router-link>
      </li>
    </ul>
  </header>
</template>

<script>
export default {
  name: "AppHeader",
};
</script>

<style lang="scss" scoped>
.header {
  background-color: #333;
  color: white;
  overflow: hidden;
  .logo {
    font-size: 24px;
    padding: 20px;
    float: left;
    width: 200px;
  }
  ul {
    float: left;
    width: calc(100% - 200px);
    margin: 0;
    li {
      padding: 20px;
      display: inline-block;
      font-size: 18px;
      a {
        color: white;
        text-decoration: none;
      }
    }
  }
}
</style>
