<script setup>
import hero from "../assets/images/hero.png";
import VueReactAngularTable from "../assets/images/VueReactAngularTable.png";
</script>

<template>
  <section>
    <figure>
      <img class="hero" :src="hero" alt="Vue.js Hero Image" />
    </figure>
    <h2>2. How does Vue differ from React and Angular?</h2>
    <figure>
      <img class="hero" :src="hero" alt="Vue.js Hero Image" />
    </figure>
    <div>
      <p>
        <u>Vue</u> is a progressive framework that uses templates, directives,
        and reactive state.
      </p>
    </div>
    <div>
      <p>
        <u>React</u> is a UI library that typically uses JSX and state hooks.
      </p>
    </div>
    <div>
      <p>
        <u>Angular</u> is a full application framework with more built-in
        structure, including routing, forms, and dependency injection.
      </p>
    </div>
    <figure>
      <img
        class="VueReactAngularTable"
        :src="VueReactAngularTable"
        alt="Vue React Angular Table"
      />
    </figure>
    <section class="component-structure">
      <h3>Anatomy of a component</h3>

      <div class="structure-grid">
        <article>
          <h4>Vue</h4>
          <p><code>StockDemo.vue</code></p>
          <ul>
            <li>
              <code>&lt;script setup&gt;</code> holds state and functions.
            </li>
            <li><code>&lt;template&gt;</code> holds the markup.</li>
            <li><code>&lt;style scoped&gt;</code> holds component styles.</li>
          </ul>
        </article>

        <article>
          <h4>React</h4>
          <p><code>StockDemo.jsx</code></p>
          <ul>
            <li>A function defines the component.</li>
            <li>Hooks such as <code>useState</code> hold state.</li>
            <li>The function returns JSX for the UI.</li>
          </ul>
        </article>

        <article>
          <h4>Angular</h4>
          <p><code>stock-demo.component.ts</code></p>
          <ul>
            <li>A TypeScript class holds state and methods.</li>
            <li><code>@Component</code> declares the template and styles.</li>
            <li>The HTML and CSS can live in separate files.</li>
          </ul>
        </article>
      </div>
    </section>
  </section>
</template>

<style scoped>
figure img.hero {
  max-width: min(100%, 50px);
  height: auto;
}
.structure-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
  gap: 1rem;
  text-align: left;
}

.structure-grid article {
  padding: 1rem;
  border: 1px solid #bbded0;
  border-radius: 12px;
  background: #f0faf6;
  color: #183c31;
}

.structure-grid h4 {
  margin: 0;
}

.structure-grid ul {
  padding-left: 1.25rem;
  line-height: 1.6;
}
</style>
