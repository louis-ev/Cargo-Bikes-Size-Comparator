<template>
  <BasicModal size="large" @close="$emit('close')">
    <template v-slot:header>
      <div>{{ $t('transport.title') }}</div>
    </template>
    <template v-slot:content>
      <div class="_transportRules">
        <div class="_langSwitch" role="group" aria-label="Language / Langue">
          <template v-for="(lang, index) in langs" :key="lang.value">
            <span v-if="index > 0" aria-hidden="true">·</span>
            <button
              type="button"
              :lang="lang.value"
              :aria-pressed="$i18n.locale === lang.value ? 'true' : 'false'"
              :class="{ 'is--active': $i18n.locale === lang.value }"
              :title="lang.title"
              @click="setLocale($i18n, lang.value)"
            >
              {{ lang.label }}
            </button>
          </template>
        </div>
        <p class="_intro">{{ $t('transport.intro') }}</p>
        <p class="_warning">{{ $t('transport.always_check') }}</p>

        <nav class="_nav" :aria-label="$t('transport.jump_to')">
          <div v-for="mode in grouped_rules" :key="mode.key" class="_navMode">
            <span>{{ modeIcon(mode.key) }} {{ $t(`transport.mode_${mode.key}`) }}</span>
            <button
              v-for="group in mode.groups"
              :key="group.key"
              type="button"
              class="_navBtn"
              @click="scrollToGroup(group.key)"
            >
              {{ groupLabel(group) }}
              <span class="_count">{{ group.rules.length }}</span>
            </button>
          </div>
        </nav>

        <div v-for="mode in grouped_rules" :key="mode.key" class="_mode">
          <h2 class="_modeName">{{ modeIcon(mode.key) }} {{ $t(`transport.mode_${mode.key}`) }}</h2>

          <section
            v-for="group in mode.groups"
            :key="group.key"
            :ref="(el) => (group_sections[group.key] = el)"
            class="_group"
          >
            <h3 class="_groupName">{{ groupLabel(group) }}</h3>

            <article v-for="rule in group.rules" :key="rule.id" class="_rule">
              <header class="_ruleHeader">
                <strong class="_operator">{{
                  rule.operator || localized(rule, 'operator')
                }}</strong>
                <span class="_scope">{{ localized(rule, 'scope') }}</span>
              </header>

              <dl class="_facts">
                <div
                  v-for="fact in factsFor(rule)"
                  :key="fact.label"
                  class="_fact"
                  :data-status="fact.status"
                >
                  <dt>{{ fact.label }}</dt>
                  <dd>{{ fact.value }}</dd>
                </div>
              </dl>

              <ul class="_notes">
                <li v-for="(note, index) in localized(rule, 'notes')" :key="index">{{ note }}</li>
              </ul>

              <footer class="_ruleFooter">
                <div class="_sources">
                  <span>{{ $t('transport.sources') }}</span>
                  <a
                    v-for="source in rule.sources"
                    :key="source.url"
                    :href="source.url"
                    target="_blank"
                    rel="noopener"
                    >{{ source.label }}
                    <em v-if="source.type === 'press'" class="_sourceType">{{
                      $t('transport.source_press')
                    }}</em>
                    ↗</a
                  >
                </div>
                <div class="_dates">
                  <span v-if="rule.effective_from">
                    {{ $t('transport.effective_from', { date: formatDate(rule.effective_from) }) }}
                  </span>
                  <span>
                    {{ $t('transport.checked_on', { date: formatDate(rule.checked_on) }) }}
                  </span>
                </div>
              </footer>
            </article>
          </section>
        </div>

        <div class="_contribute">
          <p>{{ $t('transport.contribute') }}</p>
          <a :href="mailto_link" class="_mailBtn">✉ {{ $t('transport.contribute_button') }}</a>
          <p class="_contact">{{ contact_email }}</p>
        </div>
      </div>
    </template>
  </BasicModal>
</template>
<script>
import BasicModal from '@/components/BasicModal.vue'
import transport_rules from '@/assets/transport_rules.json'
import { setLocale } from '@/helpers.js'

const MODE_ICONS = { train: '🚆', plane: '✈️' }

export default {
  components: {
    BasicModal
  },
  data() {
    return {
      transport_rules,
      langs: [
        { value: 'en', label: 'EN', title: 'English' },
        { value: 'fr', label: 'FR', title: 'Français' }
      ],
      contact_email: 'hello@louiseveillard.com'
    }
  },
  computed: {
    locale_code() {
      return this.$i18n.locale === 'fr' ? 'fr-FR' : 'en-US'
    },
    // [{ key: mode, groups: [{ key, country, rules }] }], in file order
    grouped_rules() {
      const modes = new Map()
      for (const rule of this.transport_rules) {
        if (!modes.has(rule.mode)) modes.set(rule.mode, { key: rule.mode, groups: new Map() })
        const groups = modes.get(rule.mode).groups
        const group_key = `${rule.mode}-${rule.country || 'all'}`
        if (!groups.has(group_key))
          groups.set(group_key, { key: group_key, country: rule.country, rules: [] })
        groups.get(group_key).rules.push(rule)
      }
      return Array.from(modes.values()).map((mode) => ({
        key: mode.key,
        groups: Array.from(mode.groups.values())
      }))
    },
    mailto_link() {
      const subject = this.$t('transport.mail_subject')
      const body = this.$t('transport.mail_body')
      return `mailto:${this.contact_email}?subject=${encodeURIComponent(
        subject
      )}&body=${encodeURIComponent(body)}`
    }
  },
  created() {
    // Non-reactive: group key -> section element
    this.group_sections = {}
  },
  methods: {
    setLocale,
    scrollToGroup(key) {
      this.group_sections[key]?.scrollIntoView({ behavior: 'smooth', block: 'start' })
    },
    modeIcon(mode) {
      return MODE_ICONS[mode] || ''
    },
    groupLabel(group) {
      if (!group.country) return this.$t('transport.general_rules')
      return `${this.countryFlag(group.country)} ${this.countryName(group.country)}`
    },
    factsFor(rule) {
      const t = (key) => this.$t(`transport.${key}`)
      const cargo = {
        label: t('cargo_bikes'),
        value: t(`cargo_${rule.cargo_allowed}`),
        status: rule.cargo_allowed === 'varies' ? 'varies' : 'no'
      }
      if (rule.mode === 'plane') {
        return [
          cargo,
          {
            label: t('max_battery'),
            value: rule.max_battery_wh ? `${rule.max_battery_wh} Wh` : t('not_specified'),
            status: 'no'
          },
          { label: t('cabin'), value: t(`cabin_${rule.cabin}`), status: 'varies' },
          { label: t('hold'), value: t(`hold_${rule.hold}`) }
        ]
      }
      const bag = {
        label: t('bag'),
        value: rule.bag_max_cm ? `${rule.bag_max_cm} cm` : t('not_specified')
      }
      if (rule.assembled_allowed === false) {
        return [
          cargo,
          { label: t('assembled_bike'), value: t('assembled_not_allowed'), status: 'no' },
          bag
        ]
      }
      return [
        cargo,
        {
          label: t('max_length'),
          value: rule.max_length_cm ? this.formatLength(rule.max_length_cm) : t('not_specified')
        },
        {
          label: t('max_tire_width'),
          value: rule.max_tire_width_mm
            ? this.formatTire(rule.max_tire_width_mm)
            : t('not_specified')
        },
        bag
      ]
    },
    countryFlag(code) {
      return String.fromCodePoint(...[...code.toUpperCase()].map((c) => 0x1f1a5 + c.charCodeAt(0)))
    },
    countryName(code) {
      try {
        return new Intl.DisplayNames([this.locale_code], { type: 'region' }).of(code)
      } catch {
        return code
      }
    },
    localized(rule, key) {
      return this.$i18n.locale === 'fr' ? rule[`${key}_fr`] : rule[`${key}_en`]
    },
    formatDate(date_str) {
      return new Intl.DateTimeFormat(this.locale_code, {
        day: 'numeric',
        month: 'long',
        year: 'numeric'
      }).format(new Date(date_str))
    },
    formatLength(cm) {
      if (this.$root.useInches) return `${cm} cm (${Math.round((cm / 2.54) * 10) / 10}″)`
      return `${cm} cm`
    },
    formatTire(mm) {
      return `${mm} mm (${Math.round((mm / 25.4) * 100) / 100}″)`
    }
  }
}
</script>
<style lang="scss" scoped>
._transportRules {
  padding: 1rem;
  font-size: 0.9rem;
  line-height: 1.4;
}

._langSwitch {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 0.25rem;
  margin: -0.25rem 0 0.25rem;
  font-size: 0.75rem;
  color: var(--color-text-secondary);

  button {
    padding: 0.1rem 0.2rem;
    border: none;
    background: none;
    color: inherit;
    font: inherit;
    letter-spacing: 0.05em;
    cursor: pointer;

    &:hover,
    &:focus-visible {
      color: var(--color-text);
    }

    &.is--active {
      color: var(--color-text);
      font-weight: 700;
      cursor: default;
    }
  }
}

._intro {
  margin: 0 0 0.5rem;
}

._warning {
  margin: 0 0 1.5rem;
  padding: 0.5rem 0.75rem;
  border-left: 3px solid var(--color-text);
  background: white;
  font-weight: 600;
}

._nav {
  display: flex;
  flex-flow: column nowrap;
  gap: 0.5rem;
  margin: 0 0 1.5rem;
}

._navMode {
  display: flex;
  flex-flow: row wrap;
  align-items: center;
  gap: 0.35rem 0.5rem;

  > span {
    min-width: 5rem;
    font-weight: 600;
  }
}

._navBtn {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.3rem 0.75rem;
  border: none;
  border-radius: 1rem;
  background: white;
  color: var(--color-text);
  font: inherit;
  font-weight: 600;
  cursor: pointer;

  &:hover,
  &:focus-visible {
    background: var(--color-text);
    color: white;
  }

  ._count {
    font-size: 0.75rem;
    font-weight: 400;
    opacity: 0.6;
  }
}

._mode {
  margin-bottom: 2rem;
}

._modeName {
  margin: 0 0 0.75rem;
  padding-bottom: 0.25rem;
  border-bottom: 2px solid var(--color-text);
  font-size: 1.2rem;
  font-weight: 800;
}

._group {
  margin-bottom: 1.5rem;
}

._groupName {
  position: sticky;
  top: 0;
  z-index: 1;
  margin: 0 0 0.5rem;
  padding: 0.35rem 0 0.25rem;
  font-size: 1rem;
  font-weight: 700;
  background: var(--color-background);
}

._rule {
  padding: 0.75rem;
  border-radius: 0.25rem;
  background: white;

  & + & {
    margin-top: 0.5rem;
  }
}

._ruleHeader {
  display: flex;
  flex-flow: row wrap;
  align-items: baseline;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

._operator {
  font-size: 1rem;
}

._scope {
  color: var(--color-text-secondary);
}

._facts {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(9rem, 1fr));
  gap: 0.35rem;
  margin: 0 0 0.5rem;
}

._fact {
  padding: 0.35rem 0.5rem;
  border-radius: 0.2rem;
  background: var(--color-background);

  dt {
    font-size: 0.7rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.02em;
    color: var(--color-text-secondary);
  }
  dd {
    margin: 0;
    font-weight: 600;
    font-variant-numeric: tabular-nums;
  }

  &[data-status='no'] {
    background: #f8e8e8;
    dd {
      color: #7a2020;
    }
  }
  &[data-status='varies'] {
    background: #f8f0e8;
    dd {
      color: #5a4a2d;
    }
  }
}

._notes {
  margin: 0 0 0.5rem;
  padding-left: 1.1rem;

  li + li {
    margin-top: 0.2rem;
  }
}

._ruleFooter {
  display: flex;
  flex-flow: row wrap;
  justify-content: space-between;
  gap: 0.25rem 1rem;
  font-size: 0.8rem;
}

._sources {
  display: flex;
  flex-flow: row wrap;
  gap: 0.25rem 0.75rem;

  span {
    font-weight: 600;
  }
}

._sourceType {
  padding: 0 0.3rem;
  border-radius: 0.2rem;
  background: var(--color-background);
  color: var(--color-text-secondary);
  font-style: normal;
  font-size: 0.7rem;
  text-transform: uppercase;
}

._dates {
  display: flex;
  flex-flow: row wrap;
  gap: 0.75rem;
  color: var(--color-text-secondary);
}

._contribute {
  margin-top: 1rem;
  padding: 1rem;
  border-radius: 0.25rem;
  background: white;
  text-align: center;

  p {
    margin: 0 0 0.75rem;
  }
}

._mailBtn {
  display: inline-block;
  padding: 0.5rem 1rem;
  border-radius: 0.2rem;
  background: var(--color-text);
  color: white;
  font-weight: 600;
  text-decoration: none;
}

._contact {
  margin: 0.5rem 0 0 !important;
  font-size: 0.8rem;
  color: var(--color-text-secondary);
  user-select: all;
}
</style>
