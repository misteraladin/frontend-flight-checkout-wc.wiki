## Localization Web Component

### Create Web Component with Localization

1. Create you dictionary with format `lang-[component name].ts`. Example we wanna add localization in web component `card-hotel`

    ```js
    // src/libs/molecules/card-hotel/lang-card-hotel.ts
    export default {
      en: {
        room_remain: '{total} Rooms left',
        room_empty: 'Kamar Tidak Tersedia',
      },
      id: {
        room_remain: 'Sisa {total} Kamar',
        room_empty: 'Kamar Tidak Tersedia',
      },
    };
    ```

2. And stucture folder in a whole folder is like this:
     ```
    ├── card-hotel
    │   ├── card-hotel.ce.vue
    │   ├── index.ts
    │   ├── lang-card-hotel.ts
    │   └── ...
    └── ...
    ```

3. Import that `lang-card-hotel.ts` into Web Component.

    ```js
    // src/libs/molecules/card-hotel/card-hotel.ce.vue
    <template>
      ...
      <div
        v-if="!data.cheapest_room"
        class="ma-card-hotel__room-alert"
      >
        {{ t('room_empty') }} // template usage
      </div>
      ...
    </template>

    <script setup lang="ts">
    import { useI18n } from 'vue-i18n'; // import i18n plugin
    import messages from './lang-card-hotel'; // import dictionary

    // create i18n instance
    const { t } = useI18n({
      messages,
    });

    const allotmentRemain = computed<string>(() => (price.allotment < 4
      ? t('room_remain', { total: price.allotment }) // script usage
      : ''))
    </script>
    ```

### Implement Web Component with Localization

1. Use tag `ma-i18n-host` with props `languange`.
2. Props `languange` can fill with `id` or `en`.

  ```html
  <!-- index.html -->
  <ma-i18n-host languange="id">
    <!-- all localization will work inside ma-i18n-host component -->
    <ma-card-section
      :data="JSON.stringify(store.data.sectionHotelFlashsale)"
      type="flashsale"
      full-background
    >
      ...
    </ma-card-section>
  </ma-i18n-host>
  ```
