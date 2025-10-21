<template>
  <v-app>
    <v-navigation-drawer :rail="rail" v-model="drawer" @click="rail = false" permanent>
      <v-list>
        <v-list-item title="SNC BSIT">
          <template v-slot:prepend>
            <v-avatar color="teal">
              <v-icon>mdi-account</v-icon>
            </v-avatar>
          </template>
          <!-- <template v-slot:append>
            <v-btn icon="mdi-menu" color="teal" variant="text" @click.stop="rail = !rail"></v-btn>
          </template> -->
        </v-list-item>
      </v-list>

      <v-divider></v-divider>

      <v-list density="compact" nav>
        <v-list-item prepend-icon="mdi-view-dashboard" title="Dashboard" value="dashboard" to="/"></v-list-item>
      </v-list>
    </v-navigation-drawer>


    <v-app-bar
        color="teal-darken-4"
        image="https://picsum.photos/1920/1080?random"
      >
        <template v-slot:image>
          <v-img
            gradient="to top right, rgba(19,84,122,.8), rgba(128,208,199,.8)"
          ></v-img>
        </template>

        <template v-slot:prepend>
          <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
        </template>
        <v-app-bar-title>Web Systems and Technology - Midterm Exam</v-app-bar-title>
      </v-app-bar>

    <v-main>
      <v-container>
        <slot />
      </v-container>
    </v-main>

  </v-app>
</template>

<script setup>
const drawer = ref(true);
const rail = ref(false)

</script>

<style></style>