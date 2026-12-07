<script setup>
import { ref } from "vue";
import hero from "../assets/images/hero.png";
import indexhtml from "../assets/images/indexhtml.png";
import mainjs from "../assets/images/mainjs.png";

const showStartupFlow = ref(false);
</script>

<template>
  <section>
    <figure>
      <img class="hero" :src="hero" alt="Vue.js logo" />
    </figure>

    <h2>3. What is a Vue instance and how do you create one?</h2>

    <figure>
      <img class="hero" :src="hero" alt="" />
    </figure>

    <p>
      In Vue 3, <code>createApp(App)</code> creates an application instance with
      <code>App.vue</code> as its root component.
      <code>mount("#app")</code> renders that component inside the element with
      <code>id="app"</code>.
    </p>

    <figure>
      <img
        class="code-screenshot"
        :src="indexhtml"
        alt="index.html showing the div with id app"
      />
      <figcaption>
        <code>index.html</code> provides the mount point:
        <code>&lt;div id="app"&gt;&lt;/div&gt;</code>.
      </figcaption>
    </figure>

    <figure>
      <img
        class="code-screenshot"
        :src="mainjs"
        alt="main.js showing how Vue creates and mounts the app"
      />
      <figcaption>
        <code>main.js</code> creates the app from <code>App.vue</code> and
        mounts it at <code>#app</code>.
      </figcaption>
    </figure>

    <section class="code-demo">
      <h3>Code in action</h3>

      <button
        type="button"
        :aria-expanded="showStartupFlow"
        @click="showStartupFlow = !showStartupFlow"
      >
        {{
          showStartupFlow ? "Hide startup flow" : "Show how this page started"
        }}
      </button>

      <ol v-if="showStartupFlow">
        <li><code>index.html</code> provides the <code>#app</code> element.</li>
        <li><code>main.js</code> creates and mounts the Vue app.</li>
        <li>
          <code>App.vue</code> displays the sidebar and the selected lesson.
        </li>
        <li>The Lesson 3 component displays this demo.</li>
      </ol>
    </section>
  </section>
</template>

<style scoped>
figure img.hero {
  max-width: min(100%, 50px);
  height: auto;
}

.code-screenshot {
  max-width: 100%;
  height: auto;
}

figcaption {
  margin-top: 0.5rem;
  line-height: 1.5;
}

.code-demo {
  max-width: 460px;
  margin: 2rem auto;
  padding: 1.5rem;
  border: 1px solid #bbded0;
  border-radius: 12px;
  background-color: #f0faf6;
  color: #183c31;
  text-align: center;
}

.code-demo h3 {
  margin: 0 0 0.75rem;
}

.code-demo button {
  padding: 0.5rem 1rem;
  border: 1px solid #17634b;
  border-radius: 6px;
  background-color: #17634b;
  color: white;
  font: inherit;
  cursor: pointer;
}

.code-demo ol {
  margin: 1rem 0 0;
  padding-left: 1.5rem;
  text-align: left;
  line-height: 1.6;
}
</style>
