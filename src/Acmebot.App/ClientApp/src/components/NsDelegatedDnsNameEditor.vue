<script setup lang="ts">
import { computed } from 'vue';
import { Check, Plus } from 'lucide-vue-next';

import type { SelectableDnsZone } from '@/api/types';
import { displayDnsName } from '@/utils/certificates';
import { getNsDelegatedDomain } from '@/utils/dnsNames';

const props = defineProps<{
  selectedZone: SelectableDnsZone | null;
  dnsNames: string[];
  dnsProviderName: string;
}>();

const emit = defineEmits<{
  'add-dns-name': [dnsName: string, dnsProviderName: string];
  'remove-dns-name': [dnsName: string];
}>();

const delegatedDomain = computed(() => getNsDelegatedDomain(props.selectedZone));
const candidates = computed(() => delegatedDomain.value
  ? [delegatedDomain.value, `*.${delegatedDomain.value}`]
  : []);

function hasName(name: string): boolean {
  return props.dnsNames.some((existing) => existing.toLowerCase() === name.toLowerCase());
}

function toggleName(name: string): void {
  if (hasName(name)) {
    emit('remove-dns-name', name);
    return;
  }

  if (props.selectedZone && delegatedDomain.value &&
    (!props.dnsProviderName || props.dnsProviderName === props.selectedZone.dnsProviderName)) {
    emit('add-dns-name', name, props.selectedZone.dnsProviderName);
  }
}
</script>

<template>
  <div class="form-section">
    <label class="form-label">Certificate DNS names</label>
    <p class="inline-note">
      Select the parent domain, its wildcard, or both. Select a name again to remove it.
    </p>
    <div
      class="dns-list dns-list--editable"
      role="group"
      aria-label="Certificate name options"
    >
      <button
        v-for="name in candidates"
        :key="name"
        type="button"
        class="secondary-button ns-name-option"
        :class="{ 'is-selected': hasName(name) }"
        :aria-pressed="hasName(name)"
        @click="toggleName(name)"
      >
        <Check
          v-if="hasName(name)"
          :size="16"
          aria-hidden="true"
        />
        <Plus
          v-else
          :size="16"
          aria-hidden="true"
        />
        {{ displayDnsName(name) }}
      </button>
    </div>
    <div class="form-result ns-validation-details">
      <div class="ns-validation-details__item">
        <span>Azure DNS validation zone</span>
        <strong>{{ selectedZone ? displayDnsName(selectedZone.name) : '' }}</strong>
      </div>
      <div class="ns-validation-details__item">
        <span>TXT record</span>
        <strong>@ (zone apex)</strong>
      </div>
    </div>
    <p class="inline-note">
      The parent domain must delegate this challenge zone through NS records.
      Acmebot preserves existing Azure DNS apex TXT values during validation.
    </p>
  </div>
</template>

<style scoped>
.ns-name-option {
  max-width: 100%;
  white-space: normal;
  overflow-wrap: anywhere;
}

.ns-name-option.is-selected {
  border-color: #c7e0f4;
  background: var(--color-accent-soft);
  color: #124b78;
}

.ns-name-option:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.ns-validation-details {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 16px;
}

.ns-validation-details__item {
  min-width: 0;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
}
</style>
