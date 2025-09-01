<template>
  <v-carousel height="400" show-arrows="hover" cycle hide-delimiter-background>
    <v-carousel-item>
      <v-card :color="MAIN_COLORS.primary" variant="flat" class="mx-auto">
        <v-card-item>
          <div>
            <div class="text-overline mb-1">Test</div>
            <div class="text-h6 mb-1">Headline</div>
            <div class="text-caption">
              Greyhound divisely hello coldly fonwderfully
            </div>
          </div>
        </v-card-item>

        <v-card-actions>
          <v-btn> Button </v-btn>
        </v-card-actions>
      </v-card>
    </v-carousel-item>
    <v-carousel-item
      ><v-card :color="MAIN_COLORS.secondary" variant="flat" class="mx-auto">
        <v-card-item>
          <div>
            <div class="text-overline mb-1">Test</div>
            <div class="text-h6 mb-1">Headline</div>
            <div class="text-caption">
              Greyhound divisely hello coldly fonwderfully
            </div>
          </div>
        </v-card-item>

        <v-card-actions>
          <v-btn> Button </v-btn>
        </v-card-actions>
      </v-card></v-carousel-item
    >
    <v-carousel-item
      ><v-card :color="MAIN_COLORS.accent" variant="flat" class="mx-auto">
        <v-card-item>
          <div>
            <div class="text-overline mb-1">Test</div>
            <div class="text-h6 mb-1">Headline</div>
            <div class="text-caption">
              Greyhound divisely hello coldly fonwderfully
            </div>
          </div>
        </v-card-item>

        <v-card-actions>
          <v-btn> Button </v-btn>
        </v-card-actions>
      </v-card></v-carousel-item
    >
  </v-carousel>
</template>

<script lang="ts" setup>
import { MAIN_COLORS } from "../utils/constants";
</script>
